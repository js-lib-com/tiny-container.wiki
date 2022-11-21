The Interceptor service executes custom cross-cutting logic across, before or/and after a business method each time the latter is invoked.

```java
public class CustomerService {
	@Intercepted(Audit.class)
	public Customer createCustomer(Customer customer) {
	} 
}
```

```java
public class Audit implements PreInvokeInterceptor, PostInvokeInterceptor {
	public void preInvoke(ManagedMethod method, Object[] parameters) throws Exception {
	}

	public void postInvoke(ManagedMethod method, Object[] parameters, Object value) throws Exception {
	}
}
```

 Using this annotation on private or
 * protected methods is silently ignored.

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
