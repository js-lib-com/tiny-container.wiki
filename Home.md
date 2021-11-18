## Tiny Container
Tiny Container is a light weight Java EE compliant, modular container for solutions where size and code reuse matters. It is designed for backend business services consumed by smart clients like mobile and [PWA](https://en.wikipedia.org/wiki/Progressive_web_application) applications. Tiny Container intercepts calls for business services and add cross-cutting services; one can see it as an alternative to [AOP](https://en.wikipedia.org/wiki/Aspect-oriented_programming).

![](images/container-concept.png)

Usually business services are consumed by remote clients. For this, business services are exposed for remote access via built-in connectors for [HTTP-RMI](HTTP-RMI) and REST. Adding a new protocol is a matter to write a more or less simple connector.

Being so small Tiny Container is well suited for embedded systems with limited resources like [Raspberry Pi](https://www.raspberrypi.org/), micro-services or as wrapper to isolate business code from deployment runtimes: applications or web servers, cloud services or even embed into standalone applications.

Tiny Container is highly modular, its architecture resembling mico-kernel pattern. It has a core from couple classes and container service modules loaded at runtime with standard Java service loader.

## Business Code Reuse
Business code reuse is promoted by reducing business services dependencies; in fact one can create a functional service using only Java SE and Tiny Container services exposed by standard JEE annotations. Of course for complex applications third party dependencies are required.

![](images/app-dependencies.png)

This code snippet is functional and has no dependency on Tiny Container. It can be moved without changes into another applications server.

```java
import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;
import javax.annotation.Resource;
import javax.annotation.security.RolesAllowed;
import javax.ejb.Asynchronous;
import javax.ejb.Remote;
import javax.ejb.Schedule;
import javax.ejb.Startup;
import javax.inject.Inject;

@Remote
@RolesAllowed("admin")
@Startup
public class AppService {
	@Resource(name = "service.name")
	private String name;

	@Inject
	private AppWorker worker;
	
	@PostConstruct
	public void postConstruct() { }

	@PreDestroy
	public void preDestroy() { }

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
import js.app.container.AppContainer;
import javax.inject.Inject;

public class Main {
	public static void main(String... arguments) {
		try (AppContainer container = AppContainer.create(new Module())) {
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

Unfortunately console applications have a dependency on non Java standard API: `import js.app.container.AppContainer;`, that cannot be avoided. But is the only one and, anyway, is not a dependency on Tiny Container; specific container implementation is declared on `META-INF/services/js.app.container.AppContainerProvider` and can be changed at runtime. 

And if this dependency realy bother one can confine it only on application boostrap class, by spliting above main class in two.

```java
import js.app.container.AppContainer;

public class Main {
	public static void main(String... arguments) {
		try (AppContainer container = AppContainer.create(new Module())) {
			container.getInstance(MainService.class).execute();
		}
	}
}	
```

Separated main service without any non standard depedency.

```java
import javax.inject.Inject;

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

![](images/container-services.png)

For modules description see [container modules](Modules)

## Guidelines

### Smart Clients
Client devices are not dumb anymore, for a decade or more now. There is no need to load presentation from server; load content and create presentation customized for device, on client.

### Concern Separation
Everybody knows what separation of concern is, just Tiny Container takes it seriously.

### Cat Principle
Given a certain job provides a single, obvious way to accomplish it. The name is inspired Aesop fable [The Cat and the Fox](http://fables.kids-cademy.com/play.htm?fable=the-cat-and-the-fox). It can be also found on [The Zen of Python](https://www.python.org/dev/peps/pep-0020/) phrased as: `There should be one-- and preferably only one --obvious way to do it`.
