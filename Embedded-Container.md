Tiny Container is well suited to be embedded into standalone applications that run in Java SE environment. Because it is so small it can be distributed in application archive. 

## Application Anatomy

```java
import js.embedded.container.EmbeddedContainer;

public class Bootstrap {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
			container.getInstance(MainService.class).execute();
		}
	}
}	
```

Application main service with dependencies injection.

```java
import jakarta.inject.Inject;

public class MainService {
	private final WorkerService worker;

	@Inject
	private Main(WorkerService worker) {
		this.worker = worker;
	}

	public void execute() {
		worker.process();
	}
}	
```

Configuration module for bindings definition.

```java
import js.injector.AbstractModule;

public class Module extends AbstractModule {
	protected void configure() {
		bind(MainService.class);
		bind(AppService.class);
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
