Mark annotation `js.injector.RequestScoped` is used to create instances with HTTP request scope. It is declared on types, interface or implementation classes. Once created, request instances are kept on HTTP request and reused till HTTP request processing ends.

```java
@RequestScoped
public class ClientTask {
}
```

Request instances can have asynchronous methods but cannot be instantiated from methods executed asynchronously. In fact managed request scoped classes should be instantiated only from HTTP request thread. In below sample code, `ClientTask` is instantiated inside business method that is executed by container in HTTP request thread.

```java
@RequestScoped
public class ClientTask {
	@Asynchronous
	public void createBookPDF(String ISBN) { }
}

@POST
@Path("library/book/{isbn}")
public void createBook(@PathParam("isbn") String ISBN) {
	ClientTask clientTask = container.getInstance(ClientTask.class);
	clientTask.createBookPDF(ISBN);
}
```

## Warning
Classes annotated with `@RequestScoped` should not be instantiated from [@Asynchronous](Asynchronous-Annotation) methods. Declaring business method asynchronously - either on method or its declaring class, is accepted by compiler but will generate exception on runtime.

```java
@POST
@Path("library/book/{isbn}")
@Asynchronous
public void addBook(@PathParam("isbn") String ISBN) {
	ClientTask clientTask = container.getInstance(ClientTask.class);
}
```

Above asynchronous method will throw bug error on runtime because of attempting to access HTTP context outside request thread.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
