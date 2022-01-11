Mark annotation `jakarta.enterprise.context.RequestScoped` is used to create instances with HTTP request scope. It is declared on types, interface or implementation classes. Once created, request instances are kept on Servlet HTTP request and reused until HTTP request processing end.

Deprecated Javax annotation `javax.enterprise.context.RequestScoped` is also supported.

```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class RequestInfo {
}
```

## Bindings
When declare injection binding, if the bound class is annotated with `@RequestScoped`, there is no need to explicitly declare the scope. Container injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm.

Anyway, if bound type has no scope defined - perhaps a class from a third party library, scope `in` attribute is mandatory.

```xml
<binding bind="com.business.RequestInfo" in="jakarta.enterprise.context.RequestScoped" />
```

The same goes for injection modules: scope `in` attribute is mandatory only if `@RequestScoped` is not declared on the class.

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(RequestInfo.class).in(RequestScoped.class);
	}
}
```
See [Injector Bindings](Injector-Bindings) for details.

## Instantiation
Since they are bound to HTTP request context, request scoped classes should be used only from methods executed on HTTP request thread. Therefore we cannot use request scoped instances from managed life cycle callbacks, timers or asynchronous methods; otherwise container will throw `jakarta.enterprise.context.ContextNotActiveException`.

When injecting request scoped instance we need to consider its life span compared with client class life span. Since request scoped life span is the narrowest scope, we always need to use [Proxy Provider](Proxy-Provider), as in example below.

```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class RequestInfo {
	public String getGeoLocation() { }
}
```

`RequestInfo` is used inside business method `createBook` that is executed by container in the HTTP request thread. Each client request for `createBook` method has its own request info instance.

Instead of injecting request info instance directly, we declare a generic provider and container's injector knows to inject the proxied provider able to create request info instances. Proxy provider creates and reuses the proper request info instance for every service request. Request info instance obtained in business method should be local, that is, confined to business method block.


```java
import jakarta.inject.Provider;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
	@Inject
	private Provider<RequestInfo> requestInfoProvider;

	@POST
	@Path("shopping/book/{isbn}")
	public void createBook(@PathParam("isbn") String ISBN) {
		RequestInfo requestInfo = requestInfoProvider.get();
		if(requestInfo.getGeoLocation() ...) {
		...
	}
}
```

About considerations about request scoped instances injection applies to injection types: field, constructor or method injection.

## Life Cycle
Since request scoped instances are short living and with reasonable little state it is expected to not need managed life cycle. Anyway, they do support managed life cycle, both [@PostContruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) annotations. 

```java
@RequestScoped
public class RequestInfo {
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }
}
```

Post construct method is executed when new instance is created, which is the first time the requests instance is retrieved in a particular HTTP request. When instance is reused from HTTP request attributes, post construct is not executed.

Pre destroy is executed just before HTTP request processing end. After that instance is garbage collected.

## Dependency Injection
Request scoped classes support all types of dependency injection: field, constructor and setter method. Since request scope is the narrowest of all scopes, it is safe to inject instances with any scope, including `@SessionScoped`.

```java
@RequestScoped
public class RequestInfo {
	@Inject
	private DAO dao;
}
```

## Asynchronous Methods
Request scoped instances should not be used in [@Asynchronous](Asynchronous-Annotation) methods. In sample code, declaring `buyBook` service method asynchronously - either on method or its declaring class, is accepted by compiler but will generate exception on runtime.

```java
@POST
@Path("shopping/book/{isbn}")
@Asynchronous
public void buyBook(@PathParam("isbn") String ISBN) {
	RequestInfo requestInfo = requestInfoProvider.get();
}
```

Above asynchronous method will throw `jakarta.enterprise.context.ContextNotActiveException` on runtime because of attempting to access HTTP context outside HTTP request thread.

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@ApplicationScoped](Application-Scoped-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)

Last updated 1/9/2022.
