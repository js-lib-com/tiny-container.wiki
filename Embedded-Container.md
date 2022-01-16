Tiny Container is well suited to be embedded into standalone applications that run in Java SE environment. Because it is so small it can be distributed in application archive. 

## Application Anatomy
An application using embedded container has three major components:
- bootstrap class
- injection configuration module(s)
- business interfaces and implementation classes

Only bootstrap and configuration module(s) have dependencies on non standard JEE APIs. A full functional application can be created with business classes depending only JEE API. 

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

Application main service with dependencies injection.

```java
import jakarta.inject.Inject;

public class MainService implements IMainService {
	private final IWorkerService worker;

	@Inject
	private Main(IWorkerService worker) {
		this.worker = worker;
	}

	public void run(Object... arguments) {
		worker.process();
	}
}	
```

## XML Descriptor
If one prefers to use declarative alternative to define injector bindings, should provide no arguments when create embedded container. In this case Tiny Container looks for a file `/app.xml` on application resources root. 

```java
public class Main {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create()) {
			container.getInstance(MainService.class).execute();
		}
	}
}	
```

Here is the application descriptor declaring the same bindings as above configuration module.

```xml
<app package="com.business">
	<bindings bind="MainService" />
	<bindings bind="AppService" />
</app>
```

See [Bindings Configuration](Container-Injector#Bindings-Configuration) for bindings description.
