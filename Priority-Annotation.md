`javax.annotation.Priority` can be applied to classes or parameters to indicate in what order they should be used.

It can be used on an application class that store global state to ensure it is created first. 

```java
@ApplicationScoped
@Priority(0)
public class Application {
}
```

---

- [Annotations](Annotations)
