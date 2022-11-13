Annotation `javax.ws.rs.Path` is used by [REST Service](REST-Service) to declare URL path for resource methods. `@Path` annotation works closely with [PathParam](PathParam-Annotations) annotation to declare URI template parameters - paths that contain variables.

`@Path` annotation can be declared on service classes and / or resource methods. If both are declared, they are concatenated with service path first. `@Path` annotation value is a list of one or more path segments; path separator is always slash (/) and leading separator is optional. If path value is only path separator `@Path` annotation is ignored.

Only `@Path` annotation from resource methods can have path variables and only if `@PathParam` is present. For the other types of parameters annotations path variables are not supported.

```java
@Path("/service")
public class Service {
	@Path("/hello/{name}/{age}")
	public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	}
}
```

To invoke above resource method use an URL like this: `http://server.com/rest/service/hello/Iulian%20Rotaru/58`.

Path variable should be type compatible with bound resource method parameter. If path variable cannot be converted to resource method parameter type, it is considered not matching resource method signature and REST service responds with `404 Not Found`.

If resource method does not use `@PathParam` annotation, its `@Path` annotation should not have path variables.

```java
@Path("/service")
public class Service {
	@Path("/hello")
	public String hello(@QueryParam("name") String name, @QueryParam("age") int age) {
	}
}
```

## Warning
Current implementation assume that path segment variables defined by `@Path` annotation and `@PathParam` annotations match in number, names and __order__.

## References
- [REST Service](REST-Service)
- [PathParam Annotation](PathParam-Annotation)
- [Annotations](Annotations)

---
