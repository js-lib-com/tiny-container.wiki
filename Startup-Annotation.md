Mark annotation `jakarta.ejb.Startup` accompanies [@ApplicationScoped](Application-Scoped-Annotation) annotation. It marks an application scoped class for eager initialization, during the application startup sequence. Note that without `@Startup` annotation, application scoped classes obey the general rule and are instantiated lazily.

```java
@ApplicationScoped
@Startup
public class Service {
}
```

---

- [Annotations](Annotations)
- [@ApplicationScoped](Application-Scoped-Annotation)
