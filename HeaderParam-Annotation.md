Annotation `jakarta.ws.rs.HeaderParam` is used by [REST Service](REST-Service) to bind a resource method parameter to an arbitrary HTTP header. Parameter type should be compatible with HTTP header value. Beside that, there is no restriction on used HTTP header; it can be any standard well known header or application custom.

```java
public String hello(@HeaderParam("X-Customer-Name") String name, @HeaderParam("X-Customer-Age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

To invoke above resource an HTTP request may look like this:

```http
POST /hello HTTP/1.1
X-Customer-Name: Iulian Rotaru
X-Customer-Age: 58
```

If named header is not found on HTTP request, REST service responds with `404 Not Found`. If header exists but its value cannot be converted to resource method parameter type, REST service responds with `400 Bad Request`.

## References
- [REST Service](REST-Service#header-parameters)
- [CookieParam Annotation](CookieParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
