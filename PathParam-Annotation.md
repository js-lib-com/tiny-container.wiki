Annotation `jakarta.ws.rs.PathParam` is used by [REST Service](REST-Service) to bind the value of a URI template parameter or a path segment containing the template parameter to a resource method parameter. 

`@PathParam` annotation should always be accompanied by [Path Annotation](Path-Annotation) that declares URI template and path segment variables. Segment variables name, number and order should match method parameters annotations - `@PathParam`.

```java
@Path("/hello/{name}/{age}
public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

To invoke above resource method client should use an URL like this: `http://server.com/rest/hello/Iulian%20Rotaru/58`.

Path segment should be type compatible with bound resource method parameter. If path segment cannot be converted to resource method parameter type, it is considered not matching resource method signature and REST service responds with `404 Not Found`.

## Warning
Current implementation assume that path segment variables defined by `@Path` annotation and `@PathParam` annotations match in both number and __order__.

## References
- [REST Service](REST-Service#path-parameters)
- [Annotations](Annotations)
- [Path Annotation](Path-Annotation)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
