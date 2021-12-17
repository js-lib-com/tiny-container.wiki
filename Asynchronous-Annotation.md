Used to mark a session bean method as an asynchronous method or to designate all business methods of a session bean class as asynchronous.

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
@Path("interactions/{startTime}/{endTime}")
@Asynchronous
public void loadInteractions(@PathParam("startTime") Timestamp startTime, @PathParam("startTime") Timestamp endTime) {

	QueueID queueID = container.getInstance(QueueID.class);

}
```
Above asynchronous method will throw exception because of attempting to access HTTP session outside HTTP request thread.

---

- [Annotations](Annotations)
