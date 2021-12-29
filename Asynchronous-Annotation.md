Used to mark a session bean method as an asynchronous method or to designate all business methods of a session bean class as asynchronous. Both `jakarta.ejb.Asynchronous` and `javax.ejb.Asynchronous` are supported,

```java
import javax.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

## Warn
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
