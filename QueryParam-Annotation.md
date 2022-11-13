Annotation `jakarta.ws.rs.QueryParam` is used by [REST Service](REST-Service) to bind the value(s) of a HTTP query parameter to a resource method parameter.

Names defined by `@QueryParam` annotation should match existing HTTP query parameter but order is not relevant. If named cookie is not found on HTTP request, REST service responds with 404 Not Found. If cookie exists but its value cannot be converted to resource method parameter type, REST service responds with 400 Bad Request.

```java
public String hello(@QueryParam("name") String name, @QueryParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke this resource method may look like: `http://server.com/rest/hello?name=Iulian Rotaru&age=58`.

## References
- [REST Service](REST-Service#query-parameters)
- [Annotations](Annotations)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)

---
Last updated 2/8/2022.
