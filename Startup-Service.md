By default, managed instances are created by container injector lazily, on the fly. Anyway, [@ApplicationScoped](Application-Scoped-Annotation) instances may have services that need to start from application very beginning, for example timer services. For these cases there is [@Startup](Startup-Annotation) mark annotation.

`@Startup` annotation should be used only on `@ApplicationScoped` instances and is a mark for eager creation.

```java
@ApplicationScoped
@Startup
public class Service {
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

## Project Integration
Startup service is built-in and runtime dependencies are resolved by container core. Compile dependencies are resolved by [j(s) JEE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is also included by container core.

## Related Annotations:
| Annotation | Description |
|------------|-------------|
| [@ApplicationScoped](Application-Scoped-Annotation) | Application scoped instances are bound to application life cycle; they are created on the fly then cached and reused as long the application is active. |
| [@Priority](Priority-Annotation) | The @Priority annotation can be applied to classes or parameters to indicate in what order they should be used. |
| [@Schedule](Schedule-Annotation) | Schedule a timer for automatic creation with a timeout schedule based on a cron-like time expression. |
| [@Startup](Startup-Annotation) | Mark a singleton bean for eager initialization during the application startup sequence. |
