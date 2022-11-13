Binds the value of a URI template parameter or a path segment containing the template parameter to a resource method parameter, resource class field, or resource class bean property.

```java
public String hello(@PathParam("name") String name, @PathParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

## References
- [REST Service](REST-Service#path-parameters)
- [Annotations](Annotations)
- [CookieParam Annotation](CookieParam-Annotation)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
