Declarative asynchronous execution mode for long running logic, executed in separated thread.

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-async</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

## Module Annotations

- [Asynchronous Annotation](Asynchronous-Annotation)

---

- [Container Architecture](Container-Architecture)
- [Home](Home)
