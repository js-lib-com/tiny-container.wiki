Annotation `jakarta.inject.Inject` define injection points where dependency injection is performed. `@Inject` annotation can be applied to fields, constructors and methods; may apply to instance as well as to static members but cannot be used on final fields.

When used on fields, dependency injection is performed after instance creation. For this reason injected field cannot be used on constructor since it is null.

```java
public class Service {
	@Inject
	private DAO dao;
}
```

```java
public class Service {
	private final Processor processor;
	private final DAO dao;

	@Inject
	public Service(Processor processor, DAO dao) {
		this.processor = processor;
		this.dao = dao;
	}
}
```


```java
public class Service {
	private Processor processor;
	private DAO dao;

	@Inject
	public initialize(Processor processor, DAO dao) {
		this.processor = processor;
		this.dao = dao;
	}
}
```

## Post Contruct
When use `@Inject` annotation on instance fields or methods, dependency injection is performed after instance creation and constructor execution. As a consequence dependency value is not initialized and is null while constructor is executed.

Recommended usage pattern is to finalize instance initialization on post-construct handler, see [PostConstruct Annotation](PostConstruct-Annotation). In example, there is an injected field; its value is null on constructor but can be used on post-constructor. Container guarantees that post-constructor handler is invoked after dependency injection is performed.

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

The same holds true when use `@Inject` annotation on instance method.

## Warning
When use `@Inject` annotation on instance fields or methods, on constructor execution dependency injection is not yet performed and field value is not initialized, therefore is null.

## References
- [Annotations](Annotations)
- [PostConstruct Annotation](PostConstruct-Annotation)

---
