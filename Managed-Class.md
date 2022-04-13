A managed class is created by a parent container and is a this wrapper for Java class implementing application business logic. Managed class is immutable and provides class and instance container services and facilitates remote access to business methods, via reflection. Method invocation container services are provided by [managed method](Managed-Method).

![](images/class-services.svg)

Container services are provided at relevant extension points and are grouped into:
- [Class Post-Loaded Processor](#Class-Post-Loaded-Processor): services executed after managed class creation,
- [Instance Post-Construct Processor](#Instance-Post-Construct-Processor): services executed after instances creation,
- [Instance Pre-Destroy Processor](#Instance-Pre-Destroy-Processor): services executed before instances destruction,
- [Method Invocation Processor](Managed-Method#Method-Invocation-Chain): services executed before, after or around business method logic.

Container services are implemented as extension modules - discovered and loaded at runtime with standard Java service loader. At application code level container services are declared with Java [annotations](Annotations) with runtime retention. Managed class provides an utility method for annotations scanning.

## Usage Pattern
A managed class has an `interface class` used to identify the managed class on both container classes pool and on injector bindings. Here the term `interface class` denotes a class that identify managed class and usually is indeed Java interface. Anyway, it can be as well an abstract or a concrete base class; it can also be missing in which case interface class is initialized from implementation class.

![](images/managed-class.png)

Because container uses interface class to identify managed class in its classes pool, is not possible to use the same interface class for two different managed classes.

```java
ManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
Object[] arguments = getArguments();
Value value = managedMethod.invoke(managedClass.getInstance(), arguments);
```

Managed class provides access to implementation [methods](Managed-Method) using method name, allowing business method invocation via reflection. Usual usage pattern is to obtain parent managed class from container then get the method. Managed class instance is also obtained from managed class itself.

## Class Post-Loaded Processors
These are container services executed immediately after managed class creation, but before make it available for container usage. These services are executed on container services scanning.

```java
if (service instanceof IClassPostLoadedProcessor) {
	IClassPostLoadedProcessor processor = (IClassPostLoadedProcessor) service;
	processor.onClassPostLoaded(this);
}
```

These container services generally deals with static fields initialization on implementation class, but is not limited to.

## Instance Post-Construct Processors
Managed class implements `IInstanceCreatedListener` interface and every time a new instance is created by injector its `onInstanceCreated(Object)` listener is executed. This is indeed true only for newly created instances, for instances reused from scope caches this listener is not signaled.

Managed class keeps a list of instance post-constructors initialized on service scanning and executes all of them against newly created instance. 

```java
instancePostConstructors.forEach(processor -> {
	processor.onInstancePostConstruct(instance);
});
```

New instance event is signaled so that when injector instance is returned it has all post-constructors applied.

```java
public class Service implements IService {
	@PostConstruct
	private void postConstruct() {
		log.trace("postConstruct()");
	}
}
```

To declared a post-construct hook one should use [@PostConstruct](PostConstruct-Annotation) annotation on implementation class. Interface annotation is supported but it does not make too much sense to expose a post-construct hook.

## Instance Pre-Destroy Processors
Pre-destroy processors are designed to flush internal state and release external resources when managed class is closed. These services are actually executed on and have relevance only for instances with scope that are still active when container is shutdown. For managed instances destroyed by garbage collector this processors are not executed, even if declared. 

Managed class has a close method, executed on container shutdown. This close method takes care to detect if managed class has an instance active on an injector scope cache and execute its `@PreDestroy` method.

```java
public class Service implements IService {
	@PreDestroy
	private void preDestroy() {
		log.trace("preDestroy()");
	}
}
```

To declared a pre-destroy hook one should use [@PreDestroy](PreDestroy-Annotation) annotation on implementation class. Interface annotation is supported but it does not make too much sense to expose a pre-destroy hook.
