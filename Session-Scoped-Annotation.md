Mark annotation `js.injector.SessionScoped` is used to create instances with HTTP session scope. It is declared on type, interface or implementation class.

As with all scoped annotations, if multiple threads can access a `@SessionScoped` instance, its implementation should be thread safe.

```java
@SessionScoped
public class ShoppingCart {
}
```

Session instances can have asynchronous methods but cannot be instantiated from methods executed asynchronously. In fact managed session scoped classes should be instantiated only from request thread. In sample code, `ShoppingCart` is instantiated inside request method that is executed by container in request thread.

```java
@SessionScoped
public class ShoppingCart {
}

@POST
@Path("shopping/book/{isbn}")
public void addBook(@PathParam("isbn") String isbn) {

	ShoppingCart shoppingCart = container.getInstance(ShoppingCart.class);

}
```

Above asynchronous method will throw bug error on runtime because of attempting to access HTTP session outside HTTP request thread.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

## Warning
Classes annotated with `@RequestScoped` should be thread safe and should not be instantiated from [@Asynchronous](Asynchronous-Annotation) methods. 

```java
@POST
@Path("shopping/book/{isbn}")
@Asynchronous
public void addBook(@PathParam("isbn") String isbn) {

	ShoppingCart shoppingCart = container.getInstance(ShoppingCart.class);

}
```

Declaring shopping method asynchronously - either on method or its declaring class, is accepted by compiler but will generate exception on runtime.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
