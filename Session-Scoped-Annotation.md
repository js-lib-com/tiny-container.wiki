Mark annotation `jakarta.enterprise.context.SessionScoped` is used to create instances with HTTP session scope. It is declared on types, interface or implementation classes. Once created, session instances are kept on Servlet HTTP session and reused as long as HTTP session is active.

Deprecated Javax annotation `javax.enterprise.context.SessionScoped` is also supported.

```java
@SessionScoped
public class ShoppingCart {
}
```

When declare injection binding for a session scoped class there is no need to explicitly declare the scope. Injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="com.business.ShoppingCart" in="jakarta.enterprise.context.SessionScoped" />
```

## Instantiation
Since session scoped instances are bound to HTTP session context, they should be used only from methods executed on HTTP request thread. Therefore we cannot use them from managed life cycle callbacks, timers or asynchronous methods; otherwise container will throw jakarta.enterprise.context.ContextNotActiveException.

```java
import jakarta.enterprise.context.SessionScoped;

@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}
```

When injecting session scoped instance we need to consider its life span compared with target instance life span. If target class is [@RequestScoped](Request-Scoped-Annotation) or [@SessionScoped](Session-Scoped-Annotation) we can inject instance directly; otherwise need to use [Proxy Provider](Proxy-Provider), as in example below.

`ShoppingCart` is used inside business method `buyBook` that is executed by container in the HTTP request thread. Each client using for `buyBook` method has its own shopping cart instance.

Instead of injecting shopping cart instance directly, we declare a generic provider and container's injector knows to inject the proxied provider able to create shopping cart instances. Proxy provider creates and reuses the proper shopping cart instance for every user. Shopping cart instance obtained in business method should be local, that is, confined to business method block.

```java
import jakarta.inject.Provider;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
	@Inject
	private Provider<ShoppingCart> shoppingCartProvider;

	@POST
	@Path("shopping/book/{isbn}")
	public void buyBook(@PathParam("isbn") String ISBN) {
		ShoppingCart shoppingCart = shoppingCartProvider.get();
		shoppingCart.addBook(ISBN);
	}
}
```

## Life Cycle
Session scoped classes support managed life cycle, both [@PostContruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) annotations. As will all managed instances, life cycle hooks are used to acquire and release resources.

```java
@SessionScoped
public class ShoppingCart {
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }
}
```

Post construct method is executed when new instance is created, which is the first time the session instance is retrieved in a particular HTTP session. When instance is reused from HTTP session cache, post construct is not executed.

Pre destroy is executed just before HTTP session becoming inactive, usually on user log out. After that instance is garbage collected.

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

## Asynchronous Methods
Classes annotated with `@SessionScoped` should not be instantiated from [@Asynchronous](Asynchronous-Annotation) methods. In sample code, declaring `addBook` method asynchronously - either on method or its declaring class, is accepted by compiler but will generate exception on runtime.

```java
@POST
@Path("shopping/book/{isbn}")
@Asynchronous
public void addBook(@PathParam("isbn") String ISBN) {
	ShoppingCart shoppingCart = injector.getInstance(ShoppingCart.class);
}
```

Above asynchronous method will throw `jakarta.enterprise.context.ContextNotActiveException` on runtime because of attempting to access HTTP session outside HTTP request thread.

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@ApplicationScoped](Application-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
