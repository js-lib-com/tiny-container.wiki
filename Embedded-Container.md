Standalone application with embedded container.

```java
import js.embedded.container.EmbeddedContainer;

public class Main {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
			container.getInstance(MainService.class).execute();
		}
	}
}	
```

```java
import jakarta.inject.Inject;

public class MainService {
	private final AppService service;

	@Inject
	private Main(AppService service) {
		this.service = service;
	}

	public void execute() {
		service.process();
	}
}	
```

```java
public class Module extends AbstractModule {
	@Override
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
