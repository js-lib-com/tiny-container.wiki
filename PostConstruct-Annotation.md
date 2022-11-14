Annotation `jakarta.annotation.PostConstruct` is used to mark a method that needs to be executed after class instance creation and dependency injection performed. Post-construct methods are in general used to finalize instance initialization.

`@PostConstruct` annotation can be used only on instance methods, no mater access modifier: public, package or private. Method should have no formal parameters and should be void; also method should not be final.

```java
public class Service {
	@PostConstruct
	private void postConstruct() {
	}
}
```

To declared a post-construct hook one should use `@PostConstruct` annotation on implementation class. Interface annotation is supported but it does not make too much sense to expose a post-construct hook.

## Dependency Injection
When use [@Inject](Inject-Annotation) annotation on instance fields or methods, dependency injection is performed after instance creation and constructor execution. As a consequence dependency value is not initialized and is null while constructor is executed.

Recommended usage pattern is to finalize instance initialization on post-construct handler. In example, there is an injected field; its value is null on constructor but is properly initialized on post-constructor. Container guarantees that post-constructor handler is invoked after dependency injection is performed.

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
- [PreDestroy Annotation](PreDestroy-Annotation)
- [Inject Annotation](Inject-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
