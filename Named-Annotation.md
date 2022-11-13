Annotation `jakarta.inject.Named` is a string based qualifier. It is always used with [@Inject](Inject-Annotation) and allows to create different instances of the same interface, that is, polymorphism.

The same `@Named` annotation is used for both implementation naming - or identification, and for implementation selection on injection point, in which case is used as a qualifier for `@Inject` annotation.

Be it an interface:

```java
public interface IPerson {
}
```

And two implementations, every implementation with its own name, defined by `@Named` annotation:

```java
@Named("employee")
public class Employee interface IPerson {
}
```

```java
@Named("customer")
public class Customer interface IPerson {
}
```

At injection point - in sample code field injection, `@Inject` annotation is qualified with the name that identified the implementation; this way dependency injection knows which implementation to instantiate and inject.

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
