Create application scoped instances at container start up.

By default, all managed instances are created lazily, on the fly.

```java
@ApplicationScoped
@Startup
public class Application {
	@Schedule(minute = "*/10", hour = "8-18", dayOfWeek = "Mon-Fri")
	private void timer() {}
}
```

## Application
Application global state

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
	// global state
}
```