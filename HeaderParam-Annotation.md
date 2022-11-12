

```java
public String hello(@HeaderParam("X-Customer-Name") String name, @HeaderParam("X-Customer-Age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```


## References
- [REST Service](REST-Service#header-parameters)
- [Annotations](Annotations)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
