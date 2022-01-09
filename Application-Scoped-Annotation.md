`jakarta.enterprise.context.ApplicationScoped` is a scope annotation used to mark managed classes. Application instances marked with `@ApplicationScoped` annotation are bound to application life cycle; instance are created on the fly then cached and reused as long the application is active.

Deprecated Javax annotation `javax.enterprise.context.ApplicationScoped` is also supported.



`@Singleton` annotation is declared on types, interface or implementation classes. Optionally can be accompanied by [@Startup](Startup-Annotation) and [@Priority](Priority-Annotation) annotations.

```java
@Singleton
public class Service {
}
```

`@Singleton` scope is the widest of all scopes and can be instantiated everywhere: business methods and managed life cycle callbacks, timers or asynchronous methods.

## Bindings
When declare injection binding for a request scoped class there is no need to explicitly declare the scope. Container injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="com.business.RequestInfo" in="jakarta.enterprise.context.RequestScoped" />
```

Like all scope annotations, `javax.inject.Singleton` is used on [in attribute](Injector-Bindings#in) from injector binding definition.

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Application.class).in(Singleton.class);
	}
}
```

The same injector configuration using XML descriptor.
```xml
<app package="com.business.service">
	<binding bind="Application" in="javax.inject.Singleton" />
</app>
```

## Using on Types
// WRONG:
Tiny Container does not use service annotations discovery and using `javax.inject.Singleton` on a type definition is silently ignored.

```java
@Singleton
public interface IService {
}
```
Above `javax.inject.Singleton` annotation is silently ignored. Anyway, one can keep it for code documentation stating clearly that this service has only one instance per application.

## Warning
Classes annotated with `@Singleton` should be thread safe. Therefore they should not hold mutable state or use synchronization. Business implementation should be aware that singleton instances are shared and that business methods are executed in a multi-threaded environment.

---

- [@PreDestroy](PreDestroy-Annotation)
- [Annotations](Annotations)
- [@ThreadScoped](Thread-Scoped-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)


