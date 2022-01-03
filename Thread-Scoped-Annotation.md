Mark annotation for instances bound to current thread context. A thread scoped instance is created on the fly and reused from cache as long the parent thread is alive. 

Thread scoped annotation `js.injector.ThreadScoped` defines a custom, non-standard scope defined by [Injector API](https://github.com/js-lib-com/api/tree/master/injector-api). Also note that thread scoped instances are bound to current thread only but not inherited by child threads.

```java
@ThreadScoped
public class ShoppingCart {
}
```

