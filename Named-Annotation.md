Annotation `jakarta.inject.Named` is a string based qualifier. It is always used with [@Inject](Inject-Annotation) and allows to create different instances of the same type.

```java
public class Service {
	@Inject
	@Named("employee")
	private Person employee;

	@Inject
	@Named("customer")
	private Person customer;
}
```

## References
- [Inject](Inject-Annotation)
- [Annotations](Annotations)

---
