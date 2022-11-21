[Interceptor Service](Interceptor-Service) uses `com.jslib.container.interceptor.Intercepted` annotation to declare interceptor class to be executed before or/and after method invocation.

Usually `@Intercepted` annotation is declared on specific instance method. Method should be public; using this annotation on private or protected methods is silently ignored. `@Intercepted` annotation can be used also on managed class, in which case all public method are intercepted.

```java
public class CustomerService {
	@Intercepted(Audit.class)
	public Customer createCustomer(Customer customer) {
	} 
}
```

Interceptor class should implement one or both interfaces:
- `com.jslib.container.interceptor.PreInvokeInterceptor`: interceptor logic executed before method invocation,
- `com.jslib.container.interceptor.PostInvokeInterceptor`: interceptor logic executed after method but before returning to caller.

## Warning
This annotation is not standard and should be avoided if application code portability is an issue.

## References
- [Interceptor Service](Interceptor-Service)
- [Annotations](Annotations)

---
Last updated 1/10/2022.
