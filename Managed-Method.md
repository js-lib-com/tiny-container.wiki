Managed method deals with method invocation services. It is a thin wrapper for Java method and keeps a list of invocation processors ordered by processor priority. When invoke, managed method first executes processors in sequence then delegates wrapped Java method. Managed method is also responsible for container services and annotations scanning.

## Method Invocation Chain

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
managedMethod.invoke(container.getInstance(managedClass));
```

---

[Managed Class](Managed-Class)
