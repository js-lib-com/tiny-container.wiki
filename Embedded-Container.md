Tiny Container is well suited to be embedded into standalone applications that run in Java SE environment. Because it is so small it can be distributed in application archive. And because is highly modular application should include only used container services.

## Application Anatomy
An application using embedded container has three major components:
- bootstrap class
- injection configuration module(s)
- business interfaces and implementation classes

Only bootstrap and configuration module(s) have dependencies on non standard Jakarta EE APIs. A full functional application can be created with business classes depending only Jakarta EE API. 

Bootstrap is the application starting point. It creates, configure and destroy embedded container and launch application main service. Bootstrap class depends on [j(s) Embedded Container API](https://github.com/js-lib-com/api/wiki/Embedded-Container-API).

When create embedded container we need to supply injection configuration module; multiple modules are supported.

```java
import js.embedded.container.EmbeddedContainer; // defined by j(s) Embedded Container API

public class Bootstrap {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
			container.getInstance(IMainService.class).execute(arguments);
		}
	}
}	
```

Configuration module - or modules since multiple modules are supported, are in charge with injection binding definitions. Modules depend on [j(s) Injector API](https://github.com/js-lib-com/api/wiki/Injector-API).

Multiple modules can be created into implementation packages, to keep things structured and implementation classes hidden on their packages. In below configuration module service implementations have package level visibility. Interfaces are declared in a globally visible package.

```java
import js.injector.AbstractModule; // defined by j(s) Injector API

public class Module extends AbstractModule {
	protected void configure() {
		bind(IMainService.class).to(MainServiceImpl.class);
		bind(IWorkerService.class).to(WorkerServiceImpl.class);
	}
}
```

See [bindings configuration](Container-Injector#Bindings-Configuration) and [bindings DSL](Injector-Bindings-DSL) descriptions for details.

Application main service implementation with dependencies injection. This class depends only on Jakarta EE API.

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.ejb.Asynchronous;
import jakarta.ejb.Schedule;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class MainService implements IMainService {
	private final IWorkerService worker;

	@Inject
	private Main(IWorkerService worker) {
		this.worker = worker;
	}

	@PostConstruct
	private void postConstruct() { }

	@PreDestroy
	private void preDestroy() { }

	public void execute(Object... arguments) {
		process();
	}

	@Asynchronous
	public void process() {
		worker.process();
	}

	@Schedule(minute = "30", hour = "4")
	private void timer() { }
}	
```

## XML Descriptor
If one prefers to use declarative alternative to define injector bindings, should provide no arguments when create embedded container. In this case Tiny Container looks for a file `/app.xml` on application resources root. 

```java
public class Main {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create()) {
			container.getInstance(IMainService.class).execute(arguments);
		}
	}
}	
```

Here is the application descriptor declaring the same bindings as above configuration module.

```xml
<app package="com.business">
	<bindings bind="IMainService" to="impl.MainService" />
	<bindings bind="IWorkerService" to="impl.WorkerService" />
</app>
```

See [Bindings Configuration](Container-Injector#Bindings-Configuration) for bindings description.

## Project Integration
Embedded container is provided by `tiny-core` that need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-core</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

Depending on container services used by business implementation we may need to include service modules too. For example, in our case study we need to add runtime dependencies for asynchronous and timer services.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-async</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

respective, 

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-timer</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

Bootstrap and injector configuration modules depends for compilation on [j(s) Embedded Container](https://github.com/js-lib-com/api/wiki/Embedded-Container-API), respective [j(s) Injector](https://github.com/js-lib-com/api/wiki/Injector-API) APIs, both included by container core.

Compile dependencies for business classes are resolved by [j(s) EE API](https://github.com/js-lib-com/api/wiki/JEE-API) library that is also included by container core. Business classes may have third party dependencies.

---
Last updated 1/16/2022.
