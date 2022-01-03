Mark annotation for instances bound to `current thread` context. It is declared on types, interface or implementation classes. Once created, thread instances are kept on current thread local storage and reused as long the parent thread is alive. Also note that thread scoped instances are bound to current thread only but not inherited by child threads. 

Thread scoped annotation `js.injector.ThreadScoped` defines a custom, non-standard scope - see [Injector API](https://github.com/js-lib-com/api/tree/master/injector-api). It is primarily designed for container internal use but there is no formal restriction in using it on business logic.

```java
@ThreadScoped
public class ProcessingState {
}
```

When declare injection binding for a thread scoped class there is no need to explicitly declare the scope. Injector uses scoped annotations from declared type to infer the scope. For example, in below binding configuration there is no need to declare `in` attribute but it does not harm. The same goes for injection modules - see [Injector Bindings](Injector-Bindings) for details.


```xml
<binding bind="com.business.ProcessingState" in="js.injector.ThreadScoped" />
```

## Life Cycle
Thread scoped classes does not support full managed life cycle; it does support [@PostContruct](PostConstruct-Annotation) but does not support [@PreDestroy](PreDestroy-Annotation); this is a [Known Limitation](Known-Limitations). Since it does not have the chance to release them, a thread scoped instance cannot use resource.

```java
@ThreadScoped
public class ProcessingState {
	@PostConstruct
	private void postConstruct() { }
}
```
Post construct method is executed when new instance is created, which is the first time the thread scoped instance is retrieved in current executing thread. When instance is reused from thread local storage, post construct is not executed.

## Dependency Injection
Thread scoped classes support all types of dependency injection: field, constructor and setter method, if dependency scope is [@Singleton](Singleton-Annotation). 

```java
@ThreadScoped
public class ProcessingState {
	@Inject
	private Service service;
}
```

Dependencies with scopes [@RequestScoped](Request-Scoped-Annotation) and [@SessionScoped](Session-Scoped-Annotation) can be injected only if thread scoped class is designed to be used only from HTTP request threads.

## Field Injection
Do not inject thread scoped instances into class fields using [@Inject](Inject-Annotation) annotation, by any means: field, constructor or method injection. 

In sample code, there is no compiler error or runtime exception but processing state is not predictable.

```java
@Singleton
public class Service {
	@Inject
	private ProcessingState processingState;
}
```

## Asynchronous Methods
Since [@Asynchronous](Asynchronous-Annotation) methods are executed anyway in separated threads, it makes no sense to instantiate thread scoped classes from asynchronous methods.

Asynchronous methods are executed in anonymous threads therefore thread scoped instances are visible only inside asynchronous method body. More, since asynchronous method threads are reused from a threads pool, thread scoped instances may be mixed with not predictable results.

## Warning
1. Do not declare [@PreDestroy](PreDestroy-Annotation) hook on thread scoped classes; this is a [Known Limitation](Known-Limitations). There is no compilation error but pre destroy hook is silently ignored.

```java
@ThreadScoped
public class ProcessingState {
	@PreDestroy
	private void preDestroy() { }
}
```

2. Do not use thread scope instances from asynchronous methods. In sample code below, thread scoped instance is accessed from asynchronous method with not predictable results.

```java
@POST
@Path("shopping/book/{isbn}")
@Asynchronous
public void createBook(@PathParam("isbn") String ISBN) {
	ProcessingState processingState = injector.getInstance(ProcessingState.class);
}
```

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)
