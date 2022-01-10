Create application scoped instances at container start up.

By default, all managed instances are created lazily, on the fly. If application scoped class has eager services, e.g. timers, need to use `@Startup` annotation to ensure they are started at application start up.

```java
@ApplicationScoped
@Startup
public class Application {
	@Schedule(minute = "*/10", hour = "8-18", dayOfWeek = "Mon-Fri")
	private void timer() {}
}
```

Container does not guarantee any initialization order, if there are more application scoped classes marked with `@Startup`. Use [@Priority](Priority-Annotation) to ensure a particular order.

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
## Related Annotations:
| Annotation | Description |
|------------|-------------|
| [@ApplicationScoped](Application-Scoped-Annotation) | Scope annotation to mark instances with application scope. |
| [@Priority](Priority-Annotation) | The @Priority annotation can be applied to classes or parameters to indicate in what order they should be used. |
| [@Schedule](Schedule-Annotation) | Schedule a timer for automatic creation with a timeout schedule based on a cron-like time expression. |
| [@Startup](Startup-Annotation) | Mark a singleton bean for eager initialization during the application startup sequence. |
