Annotation `jakarta.ws.rs.QueryParam` is used by [REST Service](REST-Service) to bind the value(s) of a HTTP query parameterHTTP query parameter, aka [query string](https://en.wikipedia.org/wiki/Query_string), to a resource method parameter.

Names defined by `@QueryParam` annotation should match existing HTTP query parameter but order is not relevant.

```java
public String hello(@QueryParam("name") String name, @QueryParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke this resource method may look like: `http://server.com/rest/hello?name=Iulian Rotaru&age=58`. 

If named HTTP query parameter is not found in HTTP request, REST service responds with `404 Not Found`. Also, if HTTP query parameter exists but its value cannot be converted to resource method parameter type, it is considered not matching resource method signature and REST service responds also with `404 Not Found`.

## References
- [REST Service](REST-Service#query-parameters)
- [Annotations](Annotations)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)

---
Last updated 2/8/2022.
