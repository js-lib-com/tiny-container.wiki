Declarative asynchronous execution mode for long running logic, executed in separated thread. Method is marked with [@Asynchronous](Asynchronous-Annotation) annotation.

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

## HTTP Request
Is not allowed to use HTTP request related services in a method executed asynchronously. For example, is not possible to inject instances with scope [@RequestScoped](Request-Scoped-Annotation) or [@SessionScoped](Session-Scoped-Annotation).

```java
@SessionScoped
public class ShoppingCart {
}
```

```java
@ApplicationScoped
public class Service {
	@Inject
	private Provider<ShoppingCart> shoppingCartProvider;

	@Asynchronous
	public void buyBook(@PathParam("ISBN") String ISBN) {
		Shoppingcart shoppingCart = shoppingCartProvider.get();
	}
}
```
Above asynchronous method will throw `jakarta.enterprise.context.ContextNotActiveException` on runtime because of attempting to access HTTP session outside HTTP request thread.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

## Project Integration

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-async</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

---

- [Container Architecture](Container-Architecture)
- [Home](Home)
