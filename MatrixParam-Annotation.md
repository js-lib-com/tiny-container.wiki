

```java
public String hello(@MatrixParam("name") String name, @MatrixParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```

## References
- [REST Service](REST-Service#matrix-parameters)
- [Annotations](Annotations)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)
- [QueryParam Annotation](QueryParam-Annotation)

---
Last updated 2/8/2022.
