`js.injector.SessionScoped` is used to mark instances with HTTP session scope.

As with all scoped annotations, if multiple threads can access a `@SessionScoped` instance, its implementation should be thread safe.

```java
@SessionScoped
public class ShoppingCart {
}
```

## Warning
Classes annotated with `@SessionScoped` should be thread safe.

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
