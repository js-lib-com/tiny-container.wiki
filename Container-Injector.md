Dependency injection is the only mandatory service that Tiny Container provides, plus two injection related built-in services for managed instance [life cycle](Life-Cycle-Service) and [eager startup](Startup-Service).

Tiny Container does not provide dependency injection by itself; instead it relies on external injector, that must implement `jakarta.inject` API. Deprecated `javax.inject` package is supported.

When dealing with dependency injection there are two concerns:
- bindings declaration linking a qualified type to an instance provider,
- instance creation with dependency injection and optional life span control.
 
On the other hand Jakarta EE does specifies how injection should be used, that is, how to inject instances but leaves injector bindings declaration to implementation will. Tiny Container uses [j(s) Injector API](https://github.com/js-lib-com/api/wiki/Injector-API) and does not depends on any particular implementation; injector implementation is loaded by container as Java service and should be provided at runtime. 

## Injection Types
There are three basic ways to inject dependencies: field, constructor and method injection.

Here is a simple, not qualified field injection.

```java
@Inject
private ISalesDAO salesDAO;
```

Also a field injection but qualified with a name. When binding was created, person with `developer` qualifier was linked to a developer class.

```java
@Inject
@Named("developer")
private IPerson developer;
```

If instance to inject has life span narrower that target instance we need to inject a provider, instead of direct instance injection. 

In sample code below shopping cart has [@SessionScoped](SessionScoped-Annotation). When using shopping cart on `buyBook` business method, we first get the instance from provider. Container injector knows to retrieve the right instance for current HTTP session.

```java
@ApplicationScoped
public class Service {
	@Inject
	private Provider<ShoppingCart> shoppingCardProvider;

	public void buyBook(String ISBN) {
		shoppingCartProvider.get().addBook(ISBN);
	}
}
```

Constructor injection is the recommended way to inject dependencies. It has the clear advantage of using immutable state.

```java
@ApplicationScoped
public class Service {
	private final ISalesDAO salesDAO;

	@Inject
	public Service(ISalesDAO salesDAO) {
		this.salesDAO = salesDAO;
	}
}
```

A less common injection method is to use a setter method. This may allow for some custom processing.

```java
@ApplicationScoped
public class Service {
	private ISalesDAO salesDAO;

	@Inject
	public void setSalesDAO(ISalesDAO saledDAO) {
		this.salesDAO = salesDAO;
	}
}
```

## Bindings Configuration
There are two options for injector bindings declaration: declarative via XML descriptor and imperative using module classes, but both uses exact the same attributes set. See [Injector Bindings DSL](Injector-Bindings-DSL) for attributes description.

Since it does not add non-standard dependencies XML descriptor file is the preferred way. Tiny Container searches for a hard coded file `/app.xml` in application resources root. On web applications it must be deployed on `WEB-INF/app.xml`. A binding XML element - direct child to root element, is used to declare an injector binding. All XML attributes are mapped one-to-one to bindings DSL attributes.

```xml
<app package="com.bussines">
	<binding bind="IGreetings" named="casual" to="impl.CasualGreetings" in="ApplicationScoped" />
</app>
```

Attributes with class values can use shorthand notation if `package` attribute is provided. Also scoped annotations can use simple class name. Container performs a descriptor preprocessing resolving class qualified names. After preprocessing, class attributes from sample become:
- com.bussines.IGreetings
- com.bussines.impl.CasualGreetings
- jakarta.enterprise.context.ApplicationScoped

For embedded containers there is the option to declare the bindings from above XML descriptor, using a configuration module. This method has the clear advantage of types checked by compiler but it add a dependency on [j(s) Injector API](https://github.com/js-lib-com/api/wiki/Injector-API), which is not part of Jakarta EE.

```java
import js.injector.AbstractModule; // defined by j(s) Injector API
import jakarta.enterprise.context.ApplicationScoped;

public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(IGreetings.class).named("casual").to(CasualGreetings).in(ApplicationScoped.class);
	}
}
```

Anyway, embedded container application already depends on non standard [j(s) Embedded Container API](https://github.com/js-lib-com/api/wiki/Embedded-Container-API), that could not be avoided.

To create a container using configuration modules one should provide module instances when create container. More that a single module instance are supported.

```java
import js.embedded.container.EmbeddedContainer; // defined by j(s) Embedded Container API

public class Bootstrap {
	public static void main(String... args) throws Exception {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
		}
	}
}
```

## Instance Scopes
Scopes are identified by related annotations and current container version uses next scopes:

| Annotation | Description |
|------------|-------------|
| [@ApplicationScoped](ApplicationScoped-Annotation) | Application scoped instances are bound to application life cycle; they are created on the fly then cached and reused as long the application is active. |
| [@RequestScoped](RequestScoped-Annotation) | Scope annotation to mark instances with HTTP request scope. Once created, request instances are kept on Servlet HTTP request and reused till HTTP request processing end. |
| [@SessionScoped](SessionScoped-Annotation) | Scope annotation to mark instances with HTTP session scope. Session instances are kept on Servlet HTTP session and reused as long as HTTP session is active. |
| [@Singleton](Singleton-Annotation) | Mark annotation indicating to container injector to create only one instance for a particular binding. |

Usually scope is declared on types, classes or interfaces.

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
}
```

When create bindings, injector extract scoped annotation from type and deduce binding scope. For third party types without scoped annotation we need to declare scope when declare bindings.

```java
bind(Service.class).in(ApplicationScoped.class);
```

Binding configuration overrides type level scoped annotation. If bound type has already scoped annotation, binding scope takes precedence. 

## Instance Constructor
To create an instance, injector needs a constructor. If there is no constructor defined compiler synthesize a default one. If there are multiple constructors container injector need to decide which one to use.

The rule of thumbs is to use the constructor marked with `@Inject` annotation or the default - zero parameters constructor. This is indeed the way specified by Jakarta EE.

In below case, constructor marked with the `@Inject` annotation is chosen when create the instance, even if there is default constructor defined.

```java
public class Task {
	public Task() {}

	@Inject
	public Task(String name) {}

	public Task(Properties properties) {}
}
```

In next case, `Task` class have multiple constructors, including explicit default constructor, but none annotated. In this case the default one is used for instance creation.

```java
public class Task {
	public Task() {}

	public Task(String name) {}

	public Task(Properties properties) {}
}
```

Although below `Task` class has no explicit constructor defined, it is valid because compiler takes care to synthesize the default constructor.

```java
public class Task {
}
```

If there is at least one constructor but none annotated or default, container injector throws `js.injector.ProvisionException`.

```java
public class Task {
	public Task(String name) {}
}
```

Also, the same exception is thrown if there are multiple constructors marked with `@Inject` annotation.

```java
public class Task {
	@Inject
	public Task(String name) {}

	@Inject 
	public Task(Properties properties) {}
}
```

## State Initialization
Developer must be aware that field injection occurs after instance creation - hence constructor execution, but before any method invocation, including [@PostConstruct](PostConstruct-Annotation) life cycle callback. This is indeed true for all types of field injections, not only dependencies, like [resource](Resource-Injection-Service) and [context parameter](Context-Parameter-Service) injection. 

As a consequence constructor cannot use the fields designated for injection.

```java
public class Task {
	@Inject
	private Properties properties;

	public Task() {
		// here properties field is null
	}

	@PostConstruct
	private void postConstruct() {
		// here properties field is properly initialized
	}
}
```

The canonical way to initialize instance state is the use the post-construct life cycle callback. Note that post-construction is performed for all instances created by injector, with or without scope.

## Life Cycle
Instances created by container injector has managed life cycle. Scoped instances has full life cycle managed - both instance construction and destruction, whereas instances without scope has only construction and are garbage collected when no longer used.

To give business logic the chance to integrate custom logic there are two life cycle callbacks, defined with annotations:
- [@PostContruct](PostConstruct-Annotation) - invoked when scoped instance is newly created, but not when reused from cache,
- [@PreDestroy](PreDestroy-Annotation) - invoked just after instance removed from provider cache, becoming candidate for garbage collector.

```java
@ApplicationScoped
public class Service {
	@PostConstruct
	private void postConstruct() {}

	@PreDestroy
	private void preDestroy() {}
}
```

In sample code, Task class has no scoped annotation and its binding does not define a scope. Therefore it can have only `post-construct lie cycle callback. If declared, pre-destroy callback is silently ignored.

```java
public class Task {
	@PostConstruct
	private void postConstruct() {}
}
```

Usually, life cycle callbacks are used to initialize instance state and to acquire and release resources. See [Life Cycle](Life-Cycle-Service) service description.

## Project Integration
Injector implementation is loaded by container as Java service and should be provided at runtime. 
Reference implementation is provided by [j(s) Injector](https://github.com/js-lib-com/injector/wiki) library and need to be included into project runtime dependencies. 

Compile dependencies are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is included by container core.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>js-injector</artifactId>
	<version>1.0.0</version>
	<scope>runtime</scope>
</dependency>
```

## References
- [Injector Bindings DSL](Injector-Bindings-DSL)

---
Last updated 1/16/2022.
