Annotation `com.jslib.api.transaction.Immutable` is used by [Transaction Service](Transaction-Service) to mark a transational class or method as immutable, that is, read-only transaction. `@Immutable` annotation has no parameters.

`@Immutable` annotation can be applied to both classes and methods. If applied to class all transactional methods become immutable; this can be overridden using [@Mutable](Mutable-Annotation) annotation. 

```java
@Transactional(schema = "customer")
public interface ICustomerDao {
	@Immutable
	public Customer read(String customerId) {
	}
}
```

Note that [@Transactional](Transactional-Annotation) managed classes are by default mutable. One can use [@Immutable](Immutable-Annotation) to reverse this behavior and [@Mutable](Muttable-Annotation) to select only desired methods.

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
`@Transactional` is a proprietary annotation and should be avoided if business code portability matters.

## Project Integration
`@Immutable` annotation is defined by `js-transaction-api` library. Developer should include next dependency to make compiler happy.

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
- [Mutable Annotation](Mutable-Annotation)
- [ManagedBean Annotation](ManagedBean-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
