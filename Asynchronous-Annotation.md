Marker annotation to declare a business method as asynchronous. An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. Both `jakarta.ejb.Asynchronous` and deprecated `javax.ejb.Asynchronous` are supported.

Asynchronous methods can have any access modifier and can be final but cannot be static. Usually is void, in which case should not throw any checked exception. 

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

Also, an asynchronous method can return `java.util.concurrent.Future`. If this is the case, asynchronous method is allowed to throw checked exception.

```java
import jakarta.ejb.Asynchronous;

public class BookService {
	@Asynchronous
	public Future<File> createBookPDF(String ISBN) throws BookNotFoundException { }
}
```

If `@Asynchronous` annotation is applied to type, both class or interface supported, all instance methods are executed asynchronously. Static methods are still excluded. 

## Exceptions
Tiny Container enforces Jakarta EE specification constrains and throws [Service Configuration Exception](Container-Exceptions#Service-Configuration-Exception) on container start, if:
- a static method is marked asynchronous,
- void method throws checked exception,
- non void method return other type than `java.util.concurrent.Future<T>`.

---

- [Asynchronous Service](Asynchronous-Service)
- [Annotations](Annotations)

Last updated 1/12/2022.
