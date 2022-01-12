Declarative asynchronous execution mode for business methods with long running logic. Methods to run asynchronously are marked with [@Asynchronous](Asynchronous-Annotation) annotation.

An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. 

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```


```java
public class Service {
	@Asynchronous
	public Future<File> createBookPDF(String ISBN) throws BookNotFoundException { }
}
```

Asynchronous methods can have any access modifier and can be final but cannot be static nor cand have parameters, and should be void. Also should not throw checked exceptions since there is no way to notify business logic without blocking caller thread. Anyway, if runtime exception is thrown Tiny Container dumps the stack trace to logger.

If applied to type, all instance methods are executed asynchronously. In below service class only `process` method is executed asynchronously but static `utility` is not.

```java
@Asynchronous
public class Service {
	public static void utility() {}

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

## Project Integration
Asynchronous service is provided by `tiny-async` module and need to be included into project runtime dependencies. Compile dependencies are resolved by [j(s) JEE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is included by container core.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-async</artifactId>
	<version>1.3.2</version>
	<scope>runtime</scope>
</dependency>
```
## Related Annotations:
| Annotation | Description |
|------------|-------------|
| [@Asynchronous](Asynchronous-Annotation) | Marker annotation to declare a business method as asynchronous. An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. |
