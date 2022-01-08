Mark annotation `jakarta.enterprise.context.RequestScoped` is used to create instances with HTTP request scope. It is declared on types, interface or implementation classes. Once created, request instances are kept on Servlet HTTP request and reused until HTTP request processing ends.

Deprecated Javax annotation `javax.enterprise.context.RequestScoped` is also supported.

```java
@RequestScoped
public class RequestInfo {
}
```

When declare injection binding for a request scoped class there is no need to explicitly declare the scope. Container injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="com.business.RequestInfo" in="jakarta.enterprise.context.RequestScoped" />
```

## Instantiation
Since they are bound to HTTP request context, request scoped classes should be used only from methods executed on HTTP request thread. Therefore we cannot use request scoped instances from managed life cycle callbacks, timers or asynchronous methods.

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

## Life Cycle
Request scoped classes support managed life cycle, both [@PostContruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) annotations. As will all managed instances, life cycle callbacks are used to acquire and release resources. For example, profile instance can load its state from database on post construct and save back state to database on pre destroy.

```java
@RequestScoped
public class Profile {
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }
}
```

Post construct method is executed when new instance is created, which is the first time the requets instance is retrieved in a particular HTTP request. When instance is reused from HTTP request attributes, post construct is not executed.

Pre destroy is executed just before HTTP request processing end. After that instance is garbage collected.

## Dependency Injection
Request scoped classes support all types of dependency injection: field, constructor and setter method. Since request scope is the narrowest of all scopes, it is safe to inject instances with any scope, including [@SessionScoped](Session-Scoped-Annotation).

```java
@RequestScoped
public class Profile {
	@Inject
	private DAO dao;
}
```

## Field Injection
Do not inject request instances into class fields using [@Inject](Inject-Annotation) annotation, by any means: field, constructor or method injection. Below injection will generate exception when service is instantiated because injection occurs outside a HTTP request thread and request scoped provider is not able to access HTTP request attributes, where request scoped instances are cached.

```java
@Singleton
public class Service {
	@Inject
	private Profile profile;
}
```

## Asynchronous Methods
Classes annotated with `@RequestScoped` should not be instantiated from [@Asynchronous](Asynchronous-Annotation) methods. In sample code, declaring `createBook` service method asynchronously - either on method or its declaring class, is accepted by compiler but will generate exception on runtime.

```java
@POST
@Path("shopping/book/{isbn}")
@Asynchronous
public void createBook(@PathParam("isbn") String ISBN) {
	Profile profile = injector.getInstance(Profile.class);
}
```

Above asynchronous method will throw `jakarta.enterprise.context.ContextNotActiveException` on runtime because of attempting to access HTTP context outside HTTP request thread.


---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@ThreadScoped](Thread-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
