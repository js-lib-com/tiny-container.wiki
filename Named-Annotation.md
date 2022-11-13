Annotation `jakarta.inject.Named` is a string based qualifier. It is always used with [@Inject](Inject-Annotation) and allows to create different instances of the same interface, that is, polymorphism.

```java
public interface IPerson {
}
```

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
