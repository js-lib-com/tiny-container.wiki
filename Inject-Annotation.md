Annotation `jakarta.inject.Inject` define injection points where dependency injection is performed. `@Inject` annotation can be applied to constructors, fields and methods; may apply to instance as well as to static members.

Recommend way to implement dependency injection is constructor injection. This allows for instances with immutable state - all fields final and is unit tests friendly. Also there may be complications on instance initialization - see [Post Construct](#post-construct).

The number of constructor formal parameters is not constrained.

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

When used on fields and methods, dependency injection is performed after instance creation. For this reason dependency values cannot be used on constructor since there are null.

For field dependency injection use `@Inject` annotation directly on field. It can be private, package or public, instance or static but of course cannot be final.

```java
public class Service {
	@Inject
	private DAO dao;
}
```

When container discovers method dependency injections, invoked annotated method(s) on newly create instance, with method parameters resolved. At this point is application decision if injected parameters are used to alter instance state or to be used only on method.

As with constructor injection, the number of formal parameters is not constrained.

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

Recommended usage pattern is to finalize instance initialization on post-construct handler, see [PostConstruct Annotation](PostConstruct-Annotation). In example, there is an injected field; its value is null on constructor but is properly initialized on post-constructor. Container guarantees that post-constructor handler is invoked after dependency injection is performed.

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
Field and method dependency injection is performed after constructor execution. As a consequence dependency value is null while constructor is executed.

## References
- [Annotations](Annotations)
- [PostConstruct Annotation](PostConstruct-Annotation)

---
