Identifies injectable constructors, methods, and fields. May apply to static as well as instance members.

```java
public class Service {
	@Inject
	private DAO dao;
}
```

```java
public class Service {
	private final Processor processor;
	private final DAO dao;

	@Inject
	public Service(Processor processor, DAO dao) {
		this.processor = processor;
		this.dao = dao;
	}
}
```


```java
public class Service {
	private Processor processor;
	private DAO dao;

	@Inject
	public initialize(Processor processor, DAO dao) {
		this.processor = processor;
		this.dao = dao;
	}
}
```

## References
- [Annotations](Annotations)

---
