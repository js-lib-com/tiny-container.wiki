Managed method deals, beside the actual application method invocation, with container services execution. It is the central join point where container services cross-cut business services. On application code, container services are declared with Java annotations persisted at runtime.

![](images/method-invocation.png)

It is a thin wrapper for Java method that implements business logic and keeps a list of invocation processors ordered by processor priority. Managed method is also responsible for container services and annotations scanning.

## Method Invocation Chain
Managed method invocation is the central join point for container services and business logic. When invoke, managed method first executes container services in sequence, and only after that it delegates wrapped Java method.

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
managedMethod.invoke(container.getInstance(managedClass));
```

---

[Managed Class](Managed-Class)
