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
