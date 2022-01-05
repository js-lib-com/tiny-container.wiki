Mark annotation `jakarta.enterprise.context.RequestScoped` is used to create instances with HTTP request scope. It is declared on types, interface or implementation classes. Once created, request instances are kept on Servlet HTTP request and reused until HTTP request processing end.

Deprecated Javax annotation `javax.enterprise.context.RequestScoped` is also supported.

```java
@RequestScoped
public class Profile {
}
```

When declare injection binding for a request scoped class there is no need to explicitly declare the scope. Injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="com.business.Profile" in="jakarta.enterprise.context.RequestScoped" />
```

## Instantiation
Request scoped classes should be instantiated only from methods executed on HTTP request thread. Therefore request instances injection using [@Inject](Inject-Annotation) annotation is not supported. For the same reason request instances cannot be instantiated from methods executed asynchronously, but request scoped classes can have asynchronous methods.

In below sample code, `Profile` is instantiated inside business method `createBook` that is executed by container in the HTTP request thread. Each client executing `createBook` method has its own profile instance.

```java
@RequestScoped
public class Profile {
	public BookFormat getDefaultBookFormat() { }
}

@Singleton
public class Service {
	@Inject
	private IInjector injector;

	@POST
	@Path("shopping/book/{isbn}")
	public void createBook(@PathParam("isbn") String ISBN) {
		Profile profile = injector.getInstance(Profile.class);
		switch(profile.getDefaultBookFormat()) {
		...
	}
}
```

Portable solution.


```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class Profile {
	public BookFormat getDefaultBookFormat() { }
}
```

```java
import jakarta.inject.Provider;
import jakarta.inject.Singleton;

@Singleton
public class Service {
	@Inject
	private Provider<Profile> profileProvider;

	@POST
	@Path("shopping/book/{isbn}")
	public void createBook(@PathParam("isbn") String ISBN) {
		Profile profile = profileProvider.get();
		switch(profile.getDefaultBookFormat()) {
		...
	}
}
```

## Life Cycle
Request scoped classes support managed life cycle, both [@PostContruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) annotations. As will all managed instances, life cycle hooks are used to acquire and release resources. For example, profile instance can load its state from database on post construct and save back state to database on pre destroy.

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

Above asynchronous method will throw bug error on runtime because of attempting to access HTTP context outside HTTP request thread.

```
Caused by: jakarta.enterprise.context.ContextNotActiveException: Attempt to use request context outside HTTP request thread.
```

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@ThreadScoped](Thread-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
