Annotation `jakarta.ws.rs.CookieParam` is used by [REST Service](REST-Service) to bind a resource method parameter to a HTTP cookie value. Resource method parameter type should be compatible with HTTP cookie value. 

```java
public String hello(@CookieParam("customer-name") String name, @CookieParam("customer-age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

If named cookie is not found on HTTP request REST service respond with `404 Not Found`.

## References
- [REST Service](REST-Service#cookie-parameters)
- [Annotations](Annotations)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
