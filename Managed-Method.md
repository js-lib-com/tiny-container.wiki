Managed method deals, beside the actual application method invocation, with container services execution. It is the central join point where container services cross-cut business logic. On application code, container services are declared with Java annotations persisted at runtime.

![](images/method-invocation.png)

It is a thin wrapper for Java method that implements business logic and keeps a list of invocation processors ordered by processor priority. Managed method is also responsible for container services and annotations scanning.

## Method Invocation Chain
Managed method invocation is the central join point for container services and business logic. When invoke, managed method first executes container services in sequence, and only after that it delegates wrapped Java method.

Usual pattern to invoke managed method is to obtain parent managed class form which we get the method. Parent managed class instance is also obtained from container. Method arguments, if required, can be provided after managed class instance. Also invoked method can return a value assigned with auto-cast.

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
Object[] arguments = getArguments();
Value value = managedMethod.invoke(container.getInstance(managedClass), arguments);
```

Managed method uses internally an invocation processors chain and each processor from chain is responsible for invoking the next one via `invokeNextProcessor`.

Managed method itself is an invocation processor and is indeed part of invocation processors chain. Managed method priority is arranged so that it is executed after all container services. When reach managed method processors chain is interrupted because managed method does not call `invokeNextProcessor`.

![](images/method-class.png)

---

[Managed Class](Managed-Class)
