Annotation `jakarta.ws.rs.MatrixParam` is used by [REST Service](REST-Service) to bind a resource method parameter to an HTTP request matrix parameter. Resource method parameter type should be compatible with HTTP request matrix value. 

Names defined by `@MatrixParam` annotation should match existing HTTP matrix parameter but order is not relevant.

```java
public String hello(@MatrixParam("name") String name, @MatrixParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

URL to invoke sample resource method looks like: `http://server.com/rest/hello;name=Iulian Rotaru;age=58`. Remember that matrix parameters are name/value pairs separated by semicolon (;).

If named HTTP matrix parameter is not found in HTTP request, REST service responds with `404 Not Found`. Also, if HTTP matrix parameter exists but its value cannot be converted to resource method parameter type, it is considered not matching resource method signature and REST service responds also with `404 Not Found`.

## References
- [REST Service](REST-Service#matrix-parameters)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
