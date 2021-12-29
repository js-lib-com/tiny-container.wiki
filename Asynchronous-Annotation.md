Marker annotation to declare a business method as asynchronous. An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. Both `jakarta.ejb.Asynchronous` and deprecated `javax.ejb.Asynchronous` are supported.

Asynchronous methods can have any access modifier and can be final but cannot be static nor cand have parameters, and should be void. Also should not throw checked exceptions since there is no way to notify business logic without blocking caller thread. Anyway, if runtime exception is thrown Tiny Container dumps the stack trace to logger.

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

If applied to type, all instance methods are executed asynchronously. In below service class only `process` method is executed asynchronously but static `utility` is not.

```java
@Asynchronous
public class Service {
	public static void utility() {}

	public void process() { }
}
```

## Warning
Is not allowed to use request context related services in a method executed asynchronously. For example, is not possible to inject instances with scope [@RequestScoped](Request-Scoped-Annotation) or [@SessionScoped](Session-Scoped-Annotation).

```java
@SessionScoped
public class QueueID implements Serializable {
}

@POST
@Path("interactions/{from}/{to}")
@Asynchronous
public void loadInteractions(@PathParam("from") Timestamp from, @PathParam("to") Timestamp to) {

	QueueID queueID = container.getInstance(QueueID.class);

}
```
Above asynchronous method will throw bug error on runtime because of attempting to access HTTP session outside HTTP request thread.

```
Caused by: js.lang.BugError: Attempt to use request context outside HTTP request thread.
```

---

- [Asynchronous Module](Asynchronous-Module)
- [Annotations](Annotations)
