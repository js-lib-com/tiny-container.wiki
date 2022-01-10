Declarative asynchronous execution mode for long running logic, executed in separated thread. Method is annotated with [Asynchronous Annotation](Asynchronous-Annotation).

```java
import jakarta.ejb.Asynchronous;

public class Service {
	@Asynchronous
	public void process() { }
}
```

## Project Integration

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-async</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

---

- [Container Architecture](Container-Architecture)
- [Home](Home)
