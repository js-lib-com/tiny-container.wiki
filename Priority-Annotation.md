Annotation `jakarta.annotation.Priority` can be applied to classes or parameters to indicate in what order they should be used. `@Priority` has an (signed) integer value that should be considered in natural order. Anyway, priority values should generally be non-negative, with negative values reserved for special meanings such as `undefined` or `not specified`.

Deprecated Javax annotation `javax.annotation.Priority` is also supported.

`@Priority` annotation should be used in conjunction with another annotation, as described in this page. Using `@Priority` in different contexts is silently ignored by container.

## @ApplicationScoped
When used in conjunction with [@ApplicationScoped](Application-Scoped-Annotation), `@Priority` affects initialization and destruction order. Note that by default container does not guarantee any particular order.

In order for priority to affect initialization order, application scoped class should be also marked for eager initialization using [@Startup](Startup-Annotation) annotation. Otherwise `@Priority` annotation is silently ignored.

Initialization is performed in natural ascending order whereas destruction is in reverse order. If there is a mix of application scoped instances with priority value and without, container initialize first instances with priority in ascending order then process instances without priority, with no order guaranteed; destruction is in reverse order: first instances without priority, in no particular order, then instances with priority in descending order.

It can be used on an application class that store global state to ensure it is created first. 

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
}
```

---

- [Annotations](Annotations)
- [@ApplicationScoped](Application-Scoped-Annotation)
- [@Singleton](Singleton-Annotation)
- [@Startup](Startup-Annotation)

