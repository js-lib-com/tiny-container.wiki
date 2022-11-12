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

## Exception
Cannot be used on final fields.

## Warning
When use `@Inject` annotation on instance fields or methods, on constructor execution dependency injection is not yet performed and field value is not initialized, therefore is null.

## References
- [Annotations](Annotations)
- [PostConstruct Annotation](PostConstruct-Annotation)

---
