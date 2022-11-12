Tiny Container uses `jakarta.annotation.ManagedBean` when processing dependency injection to replace dependency instance with a Java dynamic proxy. This proxy allows invoking managed methods via _member operator_, i.e. dot notation, while applying container method invocation services.

Current implementation uses @ManagedBean annotation only to enable managed proxy.

```java
@ManagedBean
@Transactional(schema = "customer")
public interface ICustomerDao {
	CustomerData readCustomerData(String phone);
}
```

```java
public class CustomerDao implements ICustomerDao {
	private final EntityManager em;
}
```
