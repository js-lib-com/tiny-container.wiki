`js.injector.SessionScoped` is used to mark instances with HTTP session scope.

As with all scoped annotations, if multiple threads can access a `@SessionScoped` instance, its implementation should be thread safe.

```java
@SessionScoped
public class ShoppingCart {
}
```

## Warning
Classes annotated with `@RequestScoped` should be thread safe and should not have [asynchronous methods](Asynchronous-Annotation).

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
