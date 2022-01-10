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



---

- [Asynchronous Module](Asynchronous-Module)
- [Annotations](Annotations)
