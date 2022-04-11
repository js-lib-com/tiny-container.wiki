The ultimate goal of writing an application is to provide some sort of services. In the abstract, there will always be a client who consumes some services fulfilling concrete business needs and in many cases cross-cutting services are needed.

Tiny Container services allow developer to focus strictly on business concerns, whereas additional, cross-cutting concerns are handled by container. Application developer is not required to be an expert at system-level programming; usually does not program transactions, security, remote access, or other services into the business logic but relies on container for these.

![](images/container-overview.svg)

In the end services are provided by business methods deployed on container. Client sends its request to a connector that route the request to container; container applies invocation services and only after that route the request to the business method. Invocation services can be executed before, after or around business method logic. For example security services are executed before whereas transaction services are executed around the business method.

Business method is defined in a business class with life cycle controller by container, for which reason the class implemented the business logic is known as managed class. There are container services enacted when managed class is loaded or managed instance is created, namely class and instance services.

## Service Extension
Container services are applied on certain container flow points. There are three kinds of container services:
- class services applied just after managed class is loaded,
- instance services applied just after managed instance is created,
- invocation services applied before, after or around managed method logic.

Tiny Container provides stock services sufficient for most use cases. All container services are optional and included into application runtime only if actually used.

Anyway, container service extensions are supported, for third party contributors. Also, for an ecosystem formed from many related application is recommended to code common functionality as container service extensions. This simplifies ecosystem services integration on application's business code.

See [Custom Service](Custom-Service) for an example of container service extension.

## Service Annotations
All Tiny Container services are declared on business code using annotations, usually standard Jakarta EE annotations. This ensure code independence on container implementation and promote code reuse; business code can be moved into any running context supporting Jakarta EE annotations.

Annotations can be applied to types, both classes and interfaces, fields and methods for all container service types: class, instance and invocation services.

This code snippet is functional and has no dependency on Tiny Container. It can be moved without changes into another applications server.

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.annotation.Resource;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ejb.Asynchronous;
import jakarta.ejb.Remote;
import jakarta.ejb.Schedule;
import jakarta.ejb.Startup;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
@Startup
@Remote
@RolesAllowed("admin")
public class BusinessService {
	@Resource(name = "service.name")
	private String name;

	@Inject
	private AppWorker worker;
	
	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }

	@Asynchronous
	public void process() { }

	@Schedule(minute = "30", hour = "4")
	private void timer() { }
}
```

Anyway, non standard Jakarta EE annotations are supported but should be used only if business code portability is not an issue.

## Dependency Injection
Dependency injection is the only mandatory service that Tiny Container provides, plus two injection related built-in services for managed instance life cycle and eager start-up.

Tiny Container does not provide dependency injection by itself; instead it relies on external injector, that must implement `javax.inject` API. Injector implementation is loaded as Java service.

On the other hand Jakarta EE does specifies how injection should be used, that is, how to create and inject instances but leaves injector bindings declaration to implementation will.

Anyway, there is an excellent solution implemented by [Google Guice](https://javadoc.io/doc/com.google.inject/guice/latest/com/google/inject/Binder.html) for bindings declaration, that uses a domain specific language - [DSL](https://en.wikipedia.org/wiki/Domain-specific_language).

Tiny Container uses the same DSL but with couple minor extensions and there are actually two options for injector bindings declaration: declarative via XML descriptor and imperative using module classes.

Both example declare the same injection bindings. First is a XML descriptor that is loaded from application resources. Root attribute `package` is used whenever a class is declared using its simple name. The other attributes are all part of injector bindings DSL.

```xml
<app package="js.tiny.container.console">
	<binding bind="javax.persistence.EntityManager" to="js.transaction.eclipselink.EntityManagerImpl" />
	<binding bind="js.tiny.container.timer.Timer" in="javax.inject.Singleton" />
	
	<binding bind="IGreetingsFactory" named="casual" to="CasualGreetingsFactory" />
	<binding bind="IGreetingsFactory" named="formal" to="FormalGreetingsFactory" />
	<binding bind="js.hera.dev.HostSystem" on="http://dht-sensor.local" />

	<binding bind="IDeviceDAO" to="DeviceDAO" in="javax.inject.Singleton" />
	<binding bind="IService" to="Service" in="javax.inject.Singleton" />
</app>
```

And here the module class that declares exactly the same injector bindings. This option has the clear advantage of type checked by compiler. Beside that, module class allows for lambda and instance bindings that are not possible with XML descriptor.

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(EntityManager.class).to(EntityManagerImpl.class);
		bind(Timer.class).in(Singleton.class);
		
		bind(IGreetingsFactory.class).named("casual").to(CasualGreetingsFactory);
		bind(IGreetingsFactory.class).named("formal").to(FormalGreetingsFactory);
		bind(HostSystem.class).on("http://dht-sensor.local");

		bind(IDeviceDAO.class).to(DeviceDAO.class).in(Singleton.class);
		bind(IService.class).to(Service.class).in(Singleton.class);
	}
}
```
Package declaration and imports was omitted for brevity. See [Injector Bindings](Injector-Bindings) for details.

## Managed Instances
In order to benefit from container provided services, class instances should be created via injection, usually using annotation. We can see injection as Java `new` operator. 

Also, the same as with Java, there is the option to create instance `reflectively` using Tiny Container APIs. This may be the only option to invoke a method when we know its name at runtime, e.g. get method name from a configuration file, from user interface or from remote.

```java
import js.tiny.container.spi.IContainer;
import js.tiny.container.spi.IManagedClass;
import js.tiny.container.spi.IManagedMethod;

public class AppService {
	@Inject
	private IContainer container;
	
	public void process() {
		IManagedClass<AppWorker> managedClass =  container.getManagedClass(AppWorker.class);
		// invoke a method at runtime when we know its name
		IManagedMethod managedMethod = managedClass.getManagedMethod("execute");
		managedMethod.invoke(container.getInstance(managedClass));
	}
}
```

Actually, above usage pattern is used by Tiny Container servlets implementation when dispatch requests to business methods.

---
Last updated 4/11/2022.
