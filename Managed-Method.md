Managed method deals, beside the actual application method invocation, with container services execution. It is the central join point where container services cross-cut business logic. On application code, container services are declared with Java annotations persisted at runtime.

![](images/method-invocation.png)

Managed method is a thin wrapper for Java method that implements business logic and keeps a list of invocation processors ordered by processor priority. Managed method is also responsible for container services and annotations scanning.

When invoke, managed method first executes container services in sequence, and only after that it delegates wrapped Java method.

Usual pattern to invoke managed method is to obtain parent managed class form which we get the method. Parent managed class instance is also obtained from container. Method arguments, if required, can be provided after managed class instance. Also invoked method can return a value assigned with auto-cast.

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
Object[] arguments = getArguments();
Value value = managedMethod.invoke(container.getInstance(managedClass), arguments);
```

## Method Invocation Chain
Managed method uses internally an invocation processors chain and each processor from chain is responsible for invoking the next one via `invokeNextProcessor`.

Managed method itself is an invocation processor and is indeed part of invocation processors chain. Managed method priority is arranged so that it is executed after all container services. When reach managed method, processors chain is interrupted because managed method does not dare to call `invokeNextProcessor`.

![](images/method-class.png)

Here is sequence diagram for method invocation with invocation processors execution. For brevity only return from method is figured but with a small imagination effort one can see return for every request message.

![](images/method-invocation-sequence.png)

As already stated every processor is responsible for calling `invokeNextProcessor` on processors chain. Processors chain has a list of invocation processors and an internal iterator on it. Managed method itself is an invocation processor and is last on the list but it does not call `invokeNextProcessor` so that processors chain is finished.

## Services Scanning
On parent [managed class](Managed-Class) creation all child managed methods are created and method services scan is executed. Current implementation consider only [IMethodInvocationProcessor](/js-lib-com/tiny-container/blob/development/tiny-spi/src/main/java/js/tiny/container/spi/IMethodInvocationProcessor.java), but only those that bind successfully to managed method. 

Invocation processor is used in two steps:
- on service scanning managed method binding is performed and invocation processor registered only if bound successfully,
- when managed method is executed, invocation processor is executed via processors chain.

```java
interface IMethodInvocationProcessor {
	boolean bind(IManagedMethod managedMethod);

	Object onMethodInvocation(IInvocationProcessorsChain chain, IInvocation invocation) throws Exception;
}
```
Invocation processor implementation is responsible for invoking next processor from chain, explicitly calling `invokeNextProcessor`. Next processor from chain can be executed before, after or between current processor logic.

Discovered invocation processors are added to managed method list; every managed method has its own processors list that can be empty. Next code snippet is from actual managed method implementation.

```java
if (service instanceof IMethodInvocationProcessor) {
	IMethodInvocationProcessor processor = (IMethodInvocationProcessor) service;
	if (processor.bind(this)) {
		invocationProcessors.add(processor);
	}
}
```

## Annotation Scanning
Managed method provides an utility method for Java annotations scanning. Since this scanning occurs at runtime, annotation should have proper retention. Scan is performed on both implementation and interface classes, in this order and return first found. Interface should be that declared by parent managed class - see [Managed Class](Managed-Class), not detected from Java method declaring class.

Annotation is declared on interface method.

```java
interface IService {
	@Asynchronous
	void task(List<Service> services);
}

class Service implements IService {
	public void task(List<Service> services) {
	}
}
```

Annotation is declared on implementation method.

```java
interface IService {
	void task(List<Service> services);
}

class Service implements IService {
	@Asynchronous
	public void task(List<Service> services) {
	}
}
```

If annotation is declared on both interface and implementation, implementation takes precedence.

---

[Managed Class](Managed-Class)
