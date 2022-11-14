Annotation `jakarta.annotation.PostConstruct` is used to mark a method that needs to be executed after class instance creation and dependency injection performed.

`@PostConstruct` annotation can be used only on instance methods, no mater access modifier: public, package or private. Method should have no formal parameters and should be void; also method should not be final.

```java
public class Service {
	@Inject
	private Customer customer;

	public Service() {
		// null pointer exception
		customer.getName();
	}

	@PostConstruct
	private void postConstruct() {
		// here customer instance is properly injected
		customer.getName();
	}
}
```

## References
- [Inject Annotation](Inject-Annotation)
- [Annotations](Annotations)

---
