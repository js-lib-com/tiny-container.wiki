Annotation `com.jslib.api.transaction.Immutable` is used by [Transaction Service](Transaction-Service) to mark a transational class or method as immutable, that is, read-only transaction. 

`@Immutable` annotation can be applied to both classes and methods. If applied to class all transactional methods become immutable; this can be overridden using [@Mutable](Mutable-Annotation) annotation. Note that [@Transactional](Transactional-Annotation) classes are by default mutable.

```java
@Transactional(schema = "customer")
public interface ICustomerDao {
	@Immutable
	public Customer read(String customerId) {
	}
}
```

## References
- [Immutable Annotation](Immutable-Annotation)
- [Mutable Annotation](Mutable-Annotation)
- [ManagedBean Annotation](ManagedBean-Annotation)
- [Annotations](Annotations)

---
