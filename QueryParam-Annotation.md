

```java
public String hello(@QueryParam("name") String name, @QueryParam("age") int age) {
	return String.format("Hello %s, of %d years old!", name, age);
}
```


## References
- [REST Service](REST-Service#query-parameters)
- [Annotations](Annotations)
- [HeaderParam Annotation](HeaderParam-Annotation)
- [MatrixParam Annotation](MatrixParam-Annotation)
- [PathParam Annotation](PathParam-Annotation)

---
Last updated 2/8/2022.
