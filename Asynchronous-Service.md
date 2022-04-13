Declarative asynchronous execution mode for business methods with long running logic. Methods to run asynchronously are marked with [@Asynchronous](Asynchronous-Annotation) annotation.

An asynchronous method returns to caller immediately; its logic is wrapped in a task that is is executed in a separated thread. Tiny Container has a pool of threads available for asynchronous tasks. If pool capacity is reached asynchronous tasks is stored and executed when a thread becomes available.

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

Asynchronous methods can have any access modifier and can be final but cannot be static. Usually is void, in which case should not throw any checked exception. Anyway, if runtime exception is thrown Tiny Container dumps the stack trace to logger.

Tiny Container observes Jakarta EE specification regarding asynchronous methods and supports Java `Future<T>` as return type. If this is the case, asynchronous method is allowed to throw checked exception that is re-thrown by future instance when try to get the value.

```java
import jakarta.ejb.Asynchronous;

public class BookService {
	@Asynchronous
	public Future<File> createBookPDF(String ISBN) throws BookNotFoundException { }
}
```

If applied to type, both class and interface supported, all instance methods are executed asynchronously. In below service class only `process` method is executed asynchronously but static `utility` is not.

```java
@Asynchronous
public class Service {
	public static void utility() {}

	public void process() { }
}
```

## Future&lt;T&gt; Usage
Be it a business method for books generation in PDF format, that is executed asynchronously. PDF generation method loads book content from some repository, throwing `BookNotFoundException` if ISBN not found. Then executes a long running process that creates the PDF file. 

When job completes, asynchronous method returns resulting file via `jakarta.ejb.AsyncResult` that is a `Future` implementation specifically designed for result return. Do not use `AsyncResult` for other purposes than to return future result from asynchronous methods.

```java
import jakarta.ejb.Asynchronous;
import jakarta.ejb.AsyncResult;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class BookService {
	@Asynchronous
	public Future<File> createBookPDF(String ISBN) throws BookNotFoundException {
		File file = ...

		return new AsyncResult<File>(file);
	}
}
```

Now, assume there is a client that uses above book service to generate a book then download it. Actual book generation happens on separated thread but future result is obtained immediately in client thread. Client is free to execute what ever processing may need; when ready, it can get file value and return it. 

If book generation fails with exception, attempting to retrieve the file with re-throw that exception.

```java
import jakarta.enterprise.context.ApplicationScoped;
import java.util.concurrent.Future;

@ApplicationScoped
public class Client {
	@Inject
	private BookService service;

	public File downloadBook(String ISBN) throws BookNotFoundException {
		Future<File> book = service.createBookPDF(ISBN);

		while(!book.isDone()) {
			// execute other tasks while book is generated
		}
		
		// next statement re-throw exception, if any thrown but service
		return book.get();
	} 
}
```

If book generation is not complete when client try to get resulting file, client thread is blocked till PDF generation is finished.

## HTTP Request
Is not allowed to use HTTP request related services in a method executed asynchronously. For example, is not possible to inject instances with scope [@RequestScoped](RequestScoped-Annotation) or [@SessionScoped](SessionScoped-Annotation).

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

## Exceptions
Tiny Container enforces Jakarta EE specification constrains and throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start, if:
- a static method is marked asynchronous,
- void method throws checked exception,
- non void method return other type than `java.util.concurrent.Future<T>`.

## Project Integration
Asynchronous service is provided by `tiny-async` module and need to be included into project runtime dependencies. Compile dependencies are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is included by container core.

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

Last updated 1/12/2022.
