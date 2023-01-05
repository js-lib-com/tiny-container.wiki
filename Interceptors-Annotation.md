[Interceptor Service](Interceptor-Service) uses `jakarta.interceptor.Interceptors` annotation to declare interceptor classes to be executed around method invocation.

Usually `@Interceptors` annotation is declared on specific instance method. Method should be public; using this annotation on private or protected methods is silently ignored. `@Interceptors` annotation can be used also on managed class, in which case all public method are intercepted.

```java
public class CustomerService {
	@Interceptors({ Validator.class, Audit.class })
	public Customer createCustomer(Customer customer) {
	} 
}
```

`@Interceptors` annotation requires a list of classes but is common to be used with a single one.

```java
public class CustomerService {
	@Interceptors(Audit.class)
	public Customer createCustomer(Customer customer) {
	} 
}
```

## References
- [Interceptor Service](Interceptor-Service)
- [Annotations](Annotations)

---
