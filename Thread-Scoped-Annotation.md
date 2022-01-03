Mark annotation for instances bound to `current thread` context. It is declared on types, interface or implementation classes. Once created, thread instances are kept on current thread local storage and reused as long the parent thread is alive. Also note that thread scoped instances are bound to current thread only but not inherited by child threads. 

Thread scoped annotation `js.injector.ThreadScoped` defines a custom, non-standard scope - see [Injector API](https://github.com/js-lib-com/api/tree/master/injector-api). It is primarily designed for container internal use but there is no formal restriction in using it on business logic.

```java
@ThreadScoped
public class RequestContext {
}
```

When declare injection binding for a thread scoped class there is no need to explicitly declare the scope. Injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="js.tiny.container.servlet.RequestContext" in="js.injector.ThreadScoped" />
```

## Instantiation


## Life Cycle
Thread scoped classes does not support full managed life cycle; it does support [@PostContruct](PostConstruct-Annotation) but does not support [@PreDestroy](PreDestroy-Annotation); this is a [Known Limitation](Known-Limitations). Since it does not have the chance to release them, a thread scoped instance cannot use resource.

```java
@SessionScoped
public class ShoppingCart {
	@PostConstruct
	private void postConstruct() { }
}
```

Post construct method is executed when new instance is created, which is the first time the thread scoped instance is retrieved in current executing thread. When instance is reused from thread local storage, post construct is not executed.

## Dependency Injection
Session scoped classes support all types of dependency injection: field, constructor and setter method. Anyway, dependency scope should not be narrower than the session scope, that is, [@RequestScoped](Request-Scoped-Annotation) is not supported.

```java
@SessionScoped
public class ShoppingCart {
	@Inject
	private Service service;
}
```

## Field Injection
Do not inject session instances into class fields using [@Inject](Inject-Annotation) annotation, by any means: field, constructor or method injection. Below injection will generate exception when service is instantiated because injection occurs outside a HTTP request thread and session scoped provider is not able to access HTTP session.

```java
@Singleton
public class Service {
	@Inject
	private ShoppingCart shoppingCart;
}
```
