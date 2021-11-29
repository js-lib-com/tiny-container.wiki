A managed class is created by a parent container and is a this wrapper for Java class implementing application business logic. Managed class is immutable and provides class and instance container services and facilitates remote access to business methods, via reflection. Method invocation container services are provided by [managed method](Managed-Method).

![](images/class-services.png)

Container services are provided at relevant extension points and are grouped into:
- [Class Post-Loaded Processor](Class-Post-Loaded-Processor): services executed after managed class creation,
- [Instance Post-Construct Processor](Instance-Post-Construct-Processor): services executed after instances creation,
- [Instance Pre-Destroy Processor](Instance-Pre-Destroy-Processor): services executed before instances destruction.

Container services are implemented as extension [modules](Modules) - discovered and loaded at runtime with standard Java service loader, and custom services are supported. At application code level container services are declared with Java [annotations](Annotations) with runtime retention. Managed class provides an utility method for annotations scanning.

A managed class has a bind declared to container injector with a scope depending on application needs. There is a method to retrieve managed class instance. On injector bindings managed class is identified by `interface class`. Here term `interface` denotes a class that identify managed class and indeed usually is Java interface. Anyway, it can be as well an abstract or a concrete base class. The point is, managed class implementation must implement or extend this `interface`.

Container uses interface class to identify managed class in its classes pool. For this reason is not possible to use the same interface class for two different managed classes.

Managed class provides access to implementation [methods](Managed-Method) via method name allowing business method invocation via reflection. Usual usage pattern is to obtain parent managed class form which we get the method. Parent managed class instance is also obtained from container.

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
Object[] arguments = getArguments();
Value value = managedMethod.invoke(container.getInstance(managedClass), arguments);
```
