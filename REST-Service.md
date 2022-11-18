REST service facilitates access to application services, based on JAX-RS annotations. This module implements only a subset of the [JSR 370](https://jcp.org/en/jsr/detail?id=370) specification, but still usable in production. 

Container REST service uses `com.jslib.container.rest.RestServlet` to expose application services, declared remote accessible with [@Remote](Remote-Annotation) annotation. In REST parlance a managed class is a _resource class_ and its managed methods are known as _resource methods_.

## Request Routing
At client level a resource method is uniquely identified by HTTP method, aka HTTP verb, and the request URL path; this is REST core concept. JAX-RS uses annotations to declare requests to resource mappings: 
- HTTP method is declared using [@HttpMethod](HttpMethod-Annotation) and related annotations,
- request URL path is declared with [@Path](Path-Annotation) annotation,
- if request URL path has variables, declare resource method parameters mapping with [@PathParam](PathParam-Annotation) annotation.

```java
@Remote
@Path("/service")
public class Service {
	@HttpMethod("POST")
	@Path("/hello/{name}/{age}")
	public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	}
}
```

To invoke above resource method use an URL like this: `http://server.com/rest/service/hello/Iulian%20Rotaru/58`.

Path variable should be type compatible with bound resource method parameter. If path variable cannot be converted to resource method parameter type, it is considered not matching resource method signature and REST service responds with `404 Not Found`.

There are multiple ways to map resource method parameters but only `@PathParam` supports URL path variables.

## Response Status
| Status Code     | Description |
|-----------------|-------------|
| 200 OK          | Resource method executed successfully and there is value returned. |
| 204 No Content  | Void resource method executed successfully. |
| 400 Bad Request | Resource method parameters are missing or cannot be converted to types required by resource method signature. See [parameters fail](#parameters-fail). |
| 401 Unauthorized | Security constraint does not allow access from current request. |
| 403 Forbidden | Server understood the request but actively refuses to process it; common cause may be Tomcat filtering by remote address. |
| 404 Not Found   | Request path does not map to any resource method or request path variables cannot be converted to types required by resource method signature. See [parameters fail](#parameters-fail). |
| 500 Internal Server Error | Exception on resource method execution. |
  
## Path Parameters
Most common way to send parameters are via request path variables. Request path is declared on resource method using [@Path](Path-Annotation) annotation and a variable has a name declared inside brackets. Variable name should match parameter name declared with [@PathParam](PathParam-Annotation) annotation.

Current implementation assume that path segment variables defined by `@Path` annotation and `@PathParam` annotations match in all name, number and __order__.

```java
@POST
@Path("hello/{name}/{age}")
@Produces("text/plain")
public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

To invoke above resource method client should use an URL like this: `http://server.com/rest/hello/Iulian%20Rotaru/58`. Returned string will be `Hello Iulian Rotaru, of 58 years old!`.

## Query Parameters
Annotation [@QueryParam](QueryParam-Annotation) is used to bind the value(s) of a HTTP query parameter - see [query string](https://en.wikipedia.org/wiki/Query_string), to a resource method parameter.

Names defined by `@QueryParam` annotation should match existing HTTP query parameter but order is not relevant.

```java
@POST
@Path("hello")
@Produces("text/plain")
public String hello(@QueryParam("name") String name, @QueryParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke this resource method may look like: `http://server.com/rest/hello?name=Iulian Rotaru&age=58`. Returned string is the same as for [Path Parameters](#path-parameters).

## Matrix Parameters
Annotation [@MatrixParam](MatrixParam-Annotation) is used to bind a resource method parameter to an HTTP request matrix parameter. Resource method parameter type should be compatible with HTTP request matrix value.

Names defined by `@MatrixParam` annotation should match existing HTTP matrix parameter but order is not relevant.

```java
@POST
@Path("hello")
@Produces("text/plain")
public String hello(@MatrixParam("name") String name, @MatrixParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke above resource method is: `http://server.com/rest/hello;name=Iulian Rotaru;age=58`.  Remember that matrix parameters are name/value pairs separated by semicolon (;).

Returned string is the same as for [Path Parameters](#path-parameters). 

## Header Parameters
Annotation [@HeaderParam](HeaderParam-Annotation) is used to bind a method parameter to an arbitrary HTTP header. Parameter type should be compatible with HTTP header value. Beside that, there is no restriction on used HTTP header; it can be any standard well known header or application custom.

```java
@POST
@Path("hello")
@Produces("text/plain")
public String hello(@HeaderParam("X-Customer-Name") String name, @HeaderParam("X-Customer-Age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke this resource method a client should use an URL like this: `http://server.com/rest/hello`, and HTTP request may be:

```http
POST /hello HTTP/1.1
X-Customer-Name: Iulian Rotaru
X-Customer-Age: 58
```

## Cookie Parameters
Annotation [@CookieParam](CookieParam-Annotation) is used to bind a resource method parameter to a HTTP cookie value. Named cookie should exist on HTTP request and its value to be convertible to the parameter type.

URL to invoke this resource method looks like: `http://server.com/rest/hello`. Returned string is the same as for [Path Parameters](#path-parameters).

```java
@POST
@Path("hello")
@Produces("text/plain")
public String hello(@CookieParam("customer-name") String name, @CookieParam("customer-age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

HTTP request message from client may look like:

```http
POST /hello HTTP/1.1
Cookie: customer-name=Iulian Rotaru; customer-age=58
```

## Parameters Fail
If a request parameter value fails to be converted into the resource method parameter type, it is considered a client error. If this failure happens during the processing of an injection for an @MatrixParam, @QueryParam, or @PathParam, an error status of `404 Not Found` is sent back to the client. If the failure happens with @HeaderParam or @CookieParam, an error response code of `400 Bad Request` is sent.

## Consume JSON
JSON serialized objects can be sent by client using entity-body and content type of `application/json`. In this case there is no annotation for resource method parameter and is known as entity parameter; note that there can be at most one entity parameter per resource method.

`@Consumes` annotation is not strictly necessary since container detects from entity-headers that request contains a JSON serialized object. Anyway, for code portability between containers is recommended to declare it explicitly.
```java
@POST
@Path("hello/person")
@Consumes(MediaType.APPLICATION_JSON)
public String hello(Person person) {
	return String.format("Hello %s, of %d years old!", person.getName(), person.getAge());
}
```

Is possible to combine entity parameter with any other parameter types and in any order but limitation for at most one entity parameter holds still true.
```java
@POST
@Path("hello/person/{profession}")
@Consumes(MediaType.APPLICATION_JSON)
public String hello(Person person, @PathParam("profession") String profession) {
	return String.format("Hello %s - %s, of %d years old!", person.getName(), profession, person.getAge());
}
```

## Produce JSON
When produce objects serialized JSON is mandatory to declare media type `application/json` using `@Produces` annotation. Resource method parameters can be of any type and in any order, including entity parameter of JSON content type. Limitation for at most one entity parameter applies in this case too.
```java
@GET
@Path("person/{name}/{age}")
@Produces(MediaType.APPLICATION_JSON)
public Person person(@PathParam("name") String name, @PathParam("age") int age) {
	return new Person(name, age);
}
```

## Project Integration
REST service is provided by `tiny-rest` module that need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-rest</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

REST service depends on [tiny-servlet](Servlet-Service) module, that is included automatically in dependencies list.

## Deployment Descriptor
REST requests must be routed to `com.jslib.container.rest.RestServlet` servlet. For this we need to declare the REST servlet on application deployment descriptor, `web.xml`. 

For REST servlet mapping we cannot use extension like `*.rmi` because REST protocol, by design, does not have file extensions. The only option we left is path selector and usually it is `/rest/*`, meaning that everything after `/rest/` is delivered to REST servlet.

```xml
<web-app>
	<listener>
		<listener-class>com.jslib.container.servlet.TinyContainer</listener-class>
	</listener>

	<servlet>
		<servlet-name>rest-servlet</servlet-name>
		<servlet-class>com.jslib.container.rest.RestServlet</servlet-class>
	</servlet>

	<servlet-mapping>
		<servlet-name>rest-servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>    
```

## References
- [Container Services](Container-Services)
- [REST SSE Service](REST-SSE-Service)
- [Path Annotation](Path-Annotation)
- [HttpMethod Annotation](HttpMethod-Annotation)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
