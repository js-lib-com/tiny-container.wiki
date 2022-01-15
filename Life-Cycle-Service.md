Container injector uses `jakarta.inject.Provider` interface to create instances. There are two kind of providers:
- provisioning provider that create a new instance every time is invoked,
- scoped provider that has a cache associated with a context and create only one instance per context.

For a managed class to be handled by a scoped provider, class binding scope should be declared. Scopes are identified by related annotations and current container version uses next scopes:
1. [@ApplicationScoped](Application-Scoped-Annotation),
2. [@Singleton](Singleton-Annotation)
3. [@SessionScoped](Session-Scoped-Annotation),
4. [@RequestScoped](Request-Scoped-Annotation).

## Scope Definition
In order to define a class scope we need to annotated the class with scope annotation. In sample code, `Service` class has application scope. When register class binding, container injector uses scoped annotation from class to infer the scope.

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
}
```

It is also possible to explicitly define or override the scope when defining class binding, note `in` attribute from binding expression.

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Service.class).in(ApplicationScoped.class);
	}
}
```

The same goes true for injector configuration using XML descriptor.

```xml
<app package="com.business">
	<binding bind="Service" in="ApplicationScoped" />
</app>
```

## Life Cycle Callbacks
A scoped provider creates a new instance on the fly - delegating the provisioning provider, caches and reuses the instance while associated context is active and removes it from cache when context is terminated. Once instance removed from cache is candidate for garbage collector.

Because container injector is responsible for both instance creation and destruction it is said that scoped instances have managed life cycle. Now is obvious that an instance with managed life cycle has a life span, controlled by container injector. To give business logic the chance to integrate custom logic there are two life cycle callbacks, defined with annotations:
- [@PostContruct](PostConstruct-Annotation) - invoked when scoped instance is newly created, but not when reused from cache,
- [@PreDestroy](PreDestroy-Annotation) - invoked just after instance removed from provider cache, becoming candidate for garbage collector.

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }
}
```

Post-construct callback is executed before any other instance method but after constructor - obviously. This is at a point when all instance fields injection was already performed; this holds true for any type of injection: dependency, resource or context parameter.

Usually, life cycle callbacks are used to initialize instance state and to acquire and release resources.

## Life Span
An instance with managed life cycle has a life span that depends on binding scope. Here life spans are listed from widest to narrowest:
1. [@ApplicationScoped](Application-Scoped-Annotation) and [@Singleton](Singleton-Annotation),
2. [@SessionScoped](Session-Scoped-Annotation),
3. [@RequestScoped](Request-Scoped-Annotation).

`@Singleton` and `@ApplicationScoped` have the same life span.

When inject a scoped instance into a client instance we need to consider both instances life span. There are two cases: if client life span is smaller to or equal with injected instance we can use direct injection, otherwise we need to use a [Proxy Provider](Proxy-Provider). The reason is obvious: avoid injected instance being destroyed while client instance is still active.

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

## Not Scoped Instances
An instance created by provisioning provider is not tracked by container's injector. Once the instance created, the injector forgets about it. The instance become tied to Java variable scope and it is garbage collected when become out of scope.

Because not scoped instances destruction is controlled by JVM, container has no chance to invoke `@PreDestroy` callback. Anyway, not scoped instances are still created by injector and `@PostConstruct` callback can be used.

```java
public class Task {
	@PostConstruct
	private void postConstruct() { }
}
```
In sample code, `Task` class has no scoped annotation and its binding does not define a scope. Therefore it can have only `@PostConstruct` callback. `@PreDestroy` callback, if declared, is silently ignored.

## Project Integration
Life Cycle service is built-in and runtime dependencies are resolved by container core. Compile dependencies are resolved by [j(s) JEE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is also included by container core.

## Related Annotations:
| Annotation | Description |
|------------|-------------|
| [@ApplicationScoped](Application-Scoped-Annotation) | Application scoped instances are bound to application life cycle; they are created on the fly then cached and reused as long the application is active. |
| [@PostConstruct](PostConstruct-Annotation) | The @PostConstruct annotation is used on a method that needs to be executed after dependency injection is done to perform any initialization. |
| [@PreDestroy](PreDestroy-Annotation) | The @PreDestroy annotation is used on methods as a callback notification to signal that the instance is in the process of being removed by the container. |
| [@RequestScoped](Request-Scoped-Annotation) | Scope annotation to mark instances with HTTP request scope. Once created, request instances are kept on Servlet HTTP request and reused till HTTP request processing end. |
| [@SessionScoped](Session-Scoped-Annotation) | Scope annotation to mark instances with HTTP session scope. Session instances are kept on Servlet HTTP session and reused as long as HTTP session is active. |
| [@Singleton](Singleton-Annotation) | Mark annotation indicating to container injector to create only one instance for a particular binding. |

Last updated 1/9/2022.
