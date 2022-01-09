Mark annotation `jakarta.ejb.Startup` accompanies [@ApplicationScoped](Application-Scoped-Annotation) annotation. It marks an application scoped class for eager initialization, during the application startup sequence. 

Using `@Startup` annotation without `@ApplicationScoped` is silently ignored. Also [@Singleton](Singleton-Annotation) annotation is treated the same as `@ApplicationScoped`.

Deprecated Javax annotation `javax.ejb.Startup` is also supported.

```java
@ApplicationScoped
@Startup
public class Service {
}
```

Note that without `@Startup` annotation, application scoped classes obey the general rule and are instantiated lazily. If application scoped class has eager services, e.g. timers, need to use `@Startup` annotation to ensure they are started at application start up.

Container does not guarantee any initialization order, if there are more application scoped classes marked with `@Startup`. Use [@Priority](Priority-Annotation) to ensure a particular order.

---

- [Annotations](Annotations)
- [@ApplicationScoped](Application-Scoped-Annotation)
- [@Singleton](Singleton-Annotation)
- [@Priority](Priority-Annotation)

Last updated 1/9/2022.
