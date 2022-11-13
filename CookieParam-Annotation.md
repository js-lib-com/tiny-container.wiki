Annotation `jakarta.ws.rs.CookieParam` is used by [REST Service](REST-Service) to bind a resource method parameter to a HTTP cookie value. Named cookie should exist and its value to be convertible to the parameter type.

```java
public String hello(@CookieParam("customer-name") String name, @CookieParam("customer-age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

HTTP request message from client may look like:

```http
POST /hello HTTP/1.1
Cookie: customer-name=Iulian Rotaru; customer-age=58
```

If named cookie is not found on HTTP request, REST service responds with `404 Not Found`. If cookie exists but its value cannot be converted to resource method parameter type, REST service responds with `400 Bad Request`.

## References
- [REST Service](REST-Service#cookie-parameters)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
