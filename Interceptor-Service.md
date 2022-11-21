The Interceptor service executes custom cross-cutting logic across, before or/and after a business method each time the latter is invoked. For that uses [@Intercepted](Intercepted-Annotation) annotation to declare interceptor class.

Usually `@Intercepted` annotation is declared on specific instance method. Method should be public; using this annotation on private or protected methods is silently ignored. `@Intercepted` annotation can be used also on managed class, in which case all public method are intercepted.

```java
public class CustomerService {
	@Intercepted(Audit.class)
	public Customer createCustomer(Customer customer) {
	} 
}
```

Depending on when interceptor class need to be executed, it should implement one of or both interceptor interfaces provided by this service:
- `com.jslib.container.interceptor.PreInvokeInterceptor`: executed before business method invocation,
- `com.jslib.container.interceptor.PostInvokeInterceptor`: executed after business method but before returning to caller.

Both interfaces provides access to managed method and invocation arguments - possible empty but never null; post-interceptor, also returned value - possible null.

```java
public class Audit implements PreInvokeInterceptor, PostInvokeInterceptor {
	public void preInvoke(ManagedMethod method, Object[] parameters) throws Exception {
	}

	public void postInvoke(ManagedMethod method, Object[] parameters, Object value) throws Exception {
	}
}
```

If interceptor logic fails, interceptor service throws `com.jslib.lang.InvocationException` and current execution context fails.

Execute custom made interceptor logic before, after or around the business methods.

## Project Integration

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-interceptor</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## References
- [Container Services](Container-Services)
- [Intercepted Annotation](Intercepted-Annotation)

---
