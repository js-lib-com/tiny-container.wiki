Tiny Container uses `jakarta.annotation.ManagedBean` to mark managed class as proxy. Current implementation ignores annotation value.

```java
@ManagedBean
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

When processing dependency injection, container replaces dependency instance with a Java dynamic proxy. This proxy allows invoking managed methods via _member operator_, i.e. dot notation, while applying container method invocation services.

```java
public class CustomerService {
	@Inject
	private ICsutomerDao customerDao;

	public Customer getCustomer(String customerId) {
		return customerDao.read(customerId);
	} 
}
```

In above sample, `customerDao.read()` is executed transactional. If `@ManagedBean` annotation would not be present on interface definition, transactional service would not be enabled for this method invocation.

## Implicit Declaration
There are annotations handled by container as implicit proxy declaration. For this cases `@ManagedBean` annotation becomes optional.

Here are currently implicit proxy annotations:
| Annotation | Description |
|------------|-------------|
| [@Transactional](Transactional-Annotation) | Execute managed method into transactional scope. |

## Warning
Tiny Container implementation of the `@ManagedBean` annotation is not standard and should be avoid if code portability is required.

## References
- [Transactional Annotation](Transactional-Annotation)
- [Annotations](Annotations)

---
Last updated 1/9/2022.
