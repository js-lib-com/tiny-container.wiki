By default, managed instances are created by container injector lazily, on the fly. Anyway, [@ApplicationScoped](ApplicationScoped-Annotation) instances may have services that need to start from application very beginning, for example timer services. For these cases there is [@Startup](Startup-Annotation) mark annotation.

`@Startup` annotation should be used only on `@ApplicationScoped` instances and is a mark for eager creation.

```java
@ApplicationScoped
@Startup
public class Service {
}
```

Container does not guarantee any initialization order, if there are more application scoped classes marked with `@Startup`. Use [@Priority](Priority-Annotation) to ensure a particular order.

## Application
Application global state can be stored in a managed class with application scope that have zero priority and is marked for eager startup. Container ensure this managed instance is created before any other managed instances and is destroyed last.

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
	// global state
}
```

## Timer Methods
Managed class that declare timer method(s) must be marked for eager instantiation. Otherwise timer method is not started, less if managed class happens to be referenced in other managed classes that are somehow instantiated.

```java
@ApplicationScoped
@Startup
public class Service {
	@Schedule()
	private void midnightTimer() {}
}
```

## Project Integration
Eager startup service is built-in and runtime dependencies are resolved by container core. Compile dependencies are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API) library that is also included by container core.

## References
- [Container Services](Container-Services)
- [ApplicationScoped Annotation](ApplicationScoped-Annotation)
- [Priority Annotation](Priority-Annotation)
- [Schedule Annotation](Schedule-Annotation)
- [Startup Annotation](Startup-Annotation)

---
Last updated 1/12/2022.
