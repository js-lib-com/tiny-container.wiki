Mark annotation `jakarta.inject.Singleton` is a scope annotation; it indicates to container injector to create only one instance for a particular binding. Singleton instance is created on the fly, then cached and reused, and destroyed at application end.

```java
@Singleton
public class Service {
}
```

This annotation is a lightweight alternative for Jakarta EE [@ApplicationScoped](ApplicationScoped-Annotation), useable on console or small web projects without dependencies on container services. All said on `@ApplicationScoped` description, including life span and life cycle management, applies also to `@Singleton` annotation.

## Reference
- [ApplicationScoped Annotation](ApplicationScoped-Annotation)
- [SessionScoped Annotation](SessionScoped-Annotation)
- [RequestScoped Annotation](RequestScoped-Annotation)
- [Annotations](Annotations)

---
Last updated 1/9/2022.
