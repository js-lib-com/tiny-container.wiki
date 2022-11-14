Annotation `com.jslib.api.transaction.Transactional` is used by [Transaction Service](Transaction-Service) to mark a managed class as transactional.

This annotation can be applied to individual methods or on entire class, in which case all public methods become transactional. `@Transactional` annotation on protected or private method is silently ignored.

`@Transactional` annotation should be declared on managed classes, probably on interface but implementation is also supported.

```java
@ManagedBean
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

## Implicit Proxy
`@Transactional` annotation has an optional `schema` element; a schema simply groups together a number of resource objects. This allows to limit the scope of resource objects accessible from a transaction boundaries. Depending on implementation, transactional schema can have alternative names, e.g. JPA name it persistence unit.

`@ManagedBean` annotation is a signal for container to create a Java dynamic proxy wrapping managed instance. But because `@Transactional` is an implicit proxy annotation, `@ManagedBean` annotation is optional and above sample can be rewritten as:

```java
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

Please note that by default transactional managed class is mutable. One can use [@Immutable](Immutable-Annotation) to reverse this behavior and [@Mutable](Muttable-Annotation) to select only desired methods.

## Warning
`@Transactional` is a proprietary annotation and should be avoided if business code portability matters.

## Project Integration
`@Transactional` annotation is defined by `js-transaction-api` library. Developer should include next dependency to make compiler happy.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-transaction-api</artifactId>
	<version>1.3</version>
</dependency>
```

## References
- [Transaction Service](Transaction-Service)
- [Immutable Annotation](Immutable-Annotation)
- [Mutable Annotation](Mutable-Annotation)
- [ManagedBean Annotation](ManagedBean-Annotation)
- [Annotations](Annotations)

---
Last updated 2/8/2022.
