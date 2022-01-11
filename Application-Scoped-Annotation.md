`jakarta.enterprise.context.ApplicationScoped` is a scope annotation used to mark managed classes. Instances marked with `@ApplicationScoped` annotation are bound to application life cycle; instance are created on the fly then cached and reused as long the application is active.

Deprecated Javax annotation `javax.enterprise.context.ApplicationScoped` is also supported.

`@ApplicationScoped` annotation is declared on types, interface or implementation classes. Optionally can be accompanied by [@Startup](Startup-Annotation) and [@Priority](Priority-Annotation) annotations.

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
}
```

`@ApplicationScoped` is the widest of all scopes and can be instantiated everywhere: business methods and managed life cycle callbacks, timers or asynchronous methods. When inject application scoped instances we never use [Proxy Provider](Proxy-Provider).

## Bindings
When declare injection binding, if bound class has `@ApplicationScoped`, there is no need to explicitly declare the scope. Container injector uses scoped annotations from declared type to infer the scope. For example, in below binding there is no need to declare `in` attribute but it does not harm. 

Anyway, if bound class has no scope annotation - perhaps a class from a third party library, `in` attribute is mandatory.
 
```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Service.class).in(ApplicationScoped.class);
	}
}
```

The same goes for injector configuration using XML descriptor - see [Injector Bindings](Injector-Bindings) for details.

```xml
<app package="com.business">
	<binding bind="Service" in="ApplicationScoped" />
</app>
```

## Life Cycle
Application scoped classes support managed life cycle, both [@PostContruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) annotations. As will all managed instances, life cycle callbacks are used to acquire and release resources.

```java
@ApplicationScoped
public class Service {
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }
}
```

Post construct method is executed only when new instance is created; when instance is reused from cache, post construct is not executed. Pre destroy is executed just before application end. 

There is no particular order on application scoped instances post construct and pre destroy callbacks execution, unless [@Startup](Startup-Annotation) and / or [@Priority](Priority-Annotation) annotations are used. See [Managed Life Cycle](Managed-Life-Cycle) for details.

## Dependency Injection
Application scoped classes support all types of dependency injection: field, constructor and setter method. Since application scoped is the widest of all scopes, we always need to use [Proxy Provider](Proxy-Provider), less if injected instance is application scoped too.

```java
@ApplicationScoped
public class Service {
	@Inject
	private DAO dao;

	@Inject
	private Provider<ShoppingCart> shoppingCartProvider;
}
```

In above sample code `DAO` class is application scoped and can be injected directly whereas `ShoppingCart` is session scoped and need to use proxy provider.

## Warning
Classes annotated with `@ApplicationScoped` should be thread safe. Therefore they should not hold mutable state or use synchronization. Business implementation should be aware that application scoped instances are shared and that business methods are executed in a multi-threaded environment.

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)

Last updated 1/9/2022.
