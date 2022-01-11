Tiny Container is a lightweight JEE compliant, modular container for solutions where size and code reuse matters. It is designed for backend business services consumed by smart clients like mobile and [PWA](https://en.wikipedia.org/wiki/Progressive_web_application) applications. Tiny Container intercepts calls for business services and add cross-cutting services; one can see it as an alternative to [AOP](https://en.wikipedia.org/wiki/Aspect-oriented_programming).

![](images/container-concept.svg)

Usually business services are consumed by remote clients. For this, business services are exposed for remote access via built-in connectors for [HTTP-RMI](HTTP-RMI) and REST. Adding a new protocol is a matter to write a more or less simple connector.

Being so small Tiny Container is well suited for embedded systems with limited resources like [Raspberry Pi](https://www.raspberrypi.org/), micro-services or as wrapper to isolate business code from deployment runtimes: applications servers, servlet servers, cloud services or even embed into standalone applications.

Tiny Container is highly modular, its architecture resembling micro-kernel pattern. It has a core from couple classes and container service modules loaded at runtime with standard Java service loader.

## Business Code Reuse
Business code reuse is promoted by reducing business services dependencies; in fact one can create a functional service using only Java SE and Tiny Container services exposed by standard JEE annotations. Of course for complex applications third party dependencies are required.

![](images/app-dependencies.svg)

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
public class AppService {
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

## Embedded
Tiny Container is designed to be embedded into standalone applications that run in Java SE environment. 

Because it is so small it can be distributed in application archive. Business logic from backend can migrate to standalone application with no changes and vice versa. `AppService` from above code sample is copied as it is into a console application.

```java
import js.embedded.container.EmbeddedContainer;
import jakarta.inject.Inject;

public class Main {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
			container.getInstance(Main.class).execute();
		}
	}

	private final AppService service;

	@Inject
	private Main(AppService service) {
		this.service = service;
	}

	private void execute() {
		service.process();
	}
}	
```

Unfortunately console applications have a dependency on non Java standard API: `import js.embedded.container.EmbeddedContainer;`, that cannot be avoided. But is the only one and, anyway, is not a dependency on Tiny Container; specific container implementation is loaded as a Java service. 

And if this dependency really bother one can confine it only on application bootstrap class, by splitting above main class in two.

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

Separated main service without any non standard dependency.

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

## Services Modularity
Tiny Container intercepts client requests for business services adding configured container services. Except for very few built-in services, all container services are provided by extension modules that can be included on application dependencies list only when needed. Container service modules are loaded at runtime with standard Java service loader.

Tiny Container can also integrate external services using service adapters. For external services business code depends only on adapter API and there is no direct dependency.

![](images/container-services.svg)

For modules description see [container services](Container-Services)

## Distributed MVC
Client devices are not dumb anymore, for a decade or more now. There is no need to load presentation from server; load content and create presentation customized for device, on client.
