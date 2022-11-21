
Usually `@Intercepted` annotation is declared on specific instance method. Method should be public; using this annotation on private or protected methods is silently ignored. `@Intercepted` annotation can be used also on managed class, in which case all public method are intercepted.

```java
public class CustomerService {
	@Intercepted(Audit.class)
	public Customer createCustomer(Customer customer) {
	} 
}
```

## References
- [Interceptor Service](Interceptor-Service)
- [Annotations](Annotations)

---
