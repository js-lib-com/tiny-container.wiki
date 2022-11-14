Annotation `com.jslib.api.transaction.Transactional` is used by [Transaction Service](Transaction-Service) to mark a managed class as transactional.

This annotation can be applied to individual methods or on entire class, in which case all public methods become transactional. Transactional annotation on protected or private method is silently ignored.

```java
@ManagedBean
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

Because `@Transactional` is an implicit proxy annotation, `@ManagedBean` annotation become optional and above sample can be rewritten as:

```java
@Transactional(schema = "customer")
public interface ICustomerDao {
}
```

## Warning
`@Transactional` is a proprietary annotation and should be avoided if business code portability matters.

## References
- [Immutable Annotation](Immutable-Annotation)
- [Mutable Annotation](Mutable-Annotation)
- [ManagedBean Annotation](ManagedBean-Annotation)
- [Annotations](Annotations)

---
