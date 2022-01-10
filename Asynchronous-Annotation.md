Marker annotation to declare a business method as asynchronous. An asynchronous method is executed in a separated thread and returns to caller immediately, after thread start. Both `jakarta.ejb.Asynchronous` and deprecated `javax.ejb.Asynchronous` are supported.

Asynchronous methods can have any access modifier and can be final but cannot be static nor cand have parameters, and should be void. Also should not throw checked exceptions.

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

If `@Asynchronous` annotation is applied to type, both class or interface supported, all instance methods are executed asynchronously. Static and final methods are still excluded. 

---

- [Asynchronous Module](Asynchronous-Module)
- [Annotations](Annotations)
