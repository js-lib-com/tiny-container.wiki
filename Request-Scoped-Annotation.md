`js.injector.RequestScoped` is used to mark instances with HTTP request scope.

As with all scoped annotations, if multiple threads can access a `@RequestScoped` instance, its implementation should be thread safe.

```java
@RequestScoped
public class ClientProfile {
}
```

## Warning
Classes annotated with `@RequestScoped` should be thread safe and should not have [asynchronous methods](Asynchronous-Annotation).

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
