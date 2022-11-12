Tiny Container uses `jakarta.annotation.ManagedBean` when processing dependency injection to replace dependency instance with a Java dynamic proxy. This proxy allows invoking managed methods via _member operator_, i.e. dot notation, while applying container method invocation services.

```java
@ManagedBean
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

```java
public class CustomerService {
	@Inject
	private ICsutomerDao customerDao;
}
```
