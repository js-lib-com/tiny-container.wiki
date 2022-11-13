Annotation `jakarta.inject.Named` is a string based qualifier. It is always used with [@Inject](Inject-Annotation) and allows to create different instances of the same interface, that is, polymorphism.

Be it an interface and two implementations:

```java
public interface IPerson {
}

public class Employee implements IPerson {
}

public class Customer implements IPerson {
}
```

On module bindings declarations take care to qualify every implementation binding with specific names.

```java
public class AppModule extends AbstractModule {
	@Override
	protected void configure() {
		bind(IPerson.class).to(Employee.class).named("employee");
		bind(IPerson.class).to(Customer.class).named("customer");
	}
}
```

At injection point, `@Inject` annotation is qualified with the name that identify the implementation - see above module declaration; this way dependency injection knows which implementation to instantiate and inject.

```java
public class Service {
	@Inject
	@Named("employee")
	private IPerson employee;

	@Inject
	@Named("customer")
	private IPerson customer;
}
```

## References
- [Inject](Inject-Annotation)
- [Annotations](Annotations)

---
Last updated 1/12/2022.
