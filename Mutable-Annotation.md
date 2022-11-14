Annotation `com.jslib.api.transaction.Mutable` is used by [Transaction Service](Transaction-Service) to mark a transational methods as mutable. `@Mutable` annotation has no parameters.

`@Mutable` annotation can be applied only to managed methods. Note that [@Transactional](Transactional-Annotation) managed classes are by default mutable. One can use [@Immutable](Immutable-Annotation) to reverse this behavior and [@Mutable](Muttable-Annotation) to select only desired methods.

```java
@Transactional(schema = "customer")
@Immutable
public interface ICustomerDao {
	@Mutable
	public Customer read(String customerId) {
	}
}
```

## Warning
`@Mutable` is a proprietary annotation and should be avoided if business code portability matters.

## Project Integration
`@Mutable` annotation is defined by `js-transaction-api` library. Developer should include next dependency to make compiler happy.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-transaction-api</artifactId>
	<version>1.3</version>
</dependency>
```

## References
- [Transaction Service](Transaction-Service)
- [Transactional Annotation](Transactional-Annotation)
- [Immutable Annotation](Immutable-Annotation)
- [ManagedBean Annotation](ManagedBean-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
