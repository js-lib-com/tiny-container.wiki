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
Session scoped classes should be instantiated only from methods executed on HTTP request thread. Therefore session instances injection using [@Inject](Inject-Annotation) annotation is not supported. For the same reason session instances cannot be instantiated from methods executed asynchronously, but session scoped classes can have asynchronous methods.

In below sample code, `ShoppingCart` is instantiated inside business method `addBook` that is executed by container in the HTTP request thread. Each client executing `addBook` method has its own instance of shopping cart but if the same client will use the method repeatedly will get the same instance - provided HTTP session is still active.

```java
@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}

@Singleton
public class Service {
	@Inject
	private IInjector injector;

	@POST
	@Path("shopping/book/{isbn}")
	public void addBook(@PathParam("isbn") String ISBN) {
		ShoppingCart shoppingCart = injector.getInstance(ShoppingCart.class);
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

Above asynchronous method will throw bug error on runtime because of attempting to access HTTP session outside HTTP request thread.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@ThreadScoped](Thread-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
