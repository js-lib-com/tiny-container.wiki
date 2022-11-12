Identifies injectable constructors, methods, and fields. May apply to static as well as instance members.

```java
public class Service {
	@Inject
	private DAO dao;
}
```

```java
public class Service {
	private final DAO dao;

	@Inject
	public Service(DAO dao) {
		this.dao = dao;
	}
}
```


```java
public class Service {
	private DAO dao;

	@Inject
	public setDAO(DAO dao) {
		this.dao = dao;
	}
}
```

## References
- [Annotations](Annotations)

---
