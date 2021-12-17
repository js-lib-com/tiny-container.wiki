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

---

- [Annotations](Annotations)
