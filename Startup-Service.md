By default, managed instances are created by container injector lazily, on the fly. Anyway, [@ApplicationScoped](ApplicationScoped-Annotation) instances may have services that need to start from application very beginning, for example timer services. For these cases there is [@Startup](Startup-Annotation) mark annotation.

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
Startup service is built-in and runtime dependencies are resolved by container core. Compile dependencies are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API) library that is also included by container core.

## References
- [Container Services](Container-Services)
- [ApplicationScoped Annotation](ApplicationScoped-Annotation)
- [Priority Annotation](Priority-Annotation)
- [Schedule Annotation](Schedule-Annotation)
- [Startup Annotation](Startup-Annotation)

---
Last updated 1/12/2022.
