Used to mark a session bean method as an asynchronous method or to designate all business methods of a session bean class as asynchronous.

```java
import javax.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

---

- [Annotations](Annotations)
