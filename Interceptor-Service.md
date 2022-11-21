The Interceptor service executes custom cross-cutting logic before or/and after a business method each time the latter is invoked. For that it uses [@Intercepted](Intercepted-Annotation) annotation to declare interceptor class.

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

```java
public class Audit implements PreInvokeInterceptor, PostInvokeInterceptor {
	public void preInvoke(ManagedMethod method, Object[] parameters) throws Exception {
	}

	public void postInvoke(ManagedMethod method, Object[] parameters, Object value) throws Exception {
	}
}
```

Both interfaces provide access to managed method and invocation arguments - possible empty but never null; post-interceptor, also returned value - possible null.

If interceptor logic fails, interceptor service throws `com.jslib.lang.InvocationException` and current execution context fails.

## Warning
Interceptor service is using not standard [Intercepted Annotation](Intercepted-Annotation) annotation and should be avoided if business code portability is desired.

## Project Integration
Interceptor service is provided by `tiny-interceptor` module and need to be included into project dependencies.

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
Last updated 1/10/2022.
