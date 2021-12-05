`javax.inject.Singleton` is used to declare instance using `in` attribute on injector binding defintion.

```xml
<app package="com.business.service">
	<binding bind="Application" in="javax.inject.Singleton" />
</app>
```

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Application.class).in(Singleton.class);
	}
}
```

## Type Annotation
Tiny Container does not use service annotations discovery and using `@Singleton` on a class definition is silently ignored.

```java
@Singleton
public interface IService {
}
```
Above `@Singleton` annotation is silently ignored. Anyway, one can keep it for code documentation stating clearly that this service has only one instance per application.

---

- [Annotations](Annotations)
