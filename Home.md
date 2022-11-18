Tiny Container is a lightweight Jakarta EE compliant, modular container for solutions where size and code reuse matters. 

Tiny Container is not a full Jakarta EE application server; it implements only a subset of the specifications but that covers practical use cases. Applications written for Tiny Container can migrate without changes to other application servers but vice versa is not necessarily true.

It is designed for backend business services from a [Jamstack](https://en.wikipedia.org/wiki/Jamstack), consumed by smart clients like mobile and [PWA](https://en.wikipedia.org/wiki/Progressive_web_application) applications. Tiny Container intercepts calls for business services and add cross-cutting services; one can see it as an alternative to [AOP](https://en.wikipedia.org/wiki/Aspect-oriented_programming).

![](images/container-concept.svg)

Usually business services are consumed by remote clients. For this, business services are exposed for remote access via built-in connectors using [HTTP-RMI](HTTP-RMI-Service) and [REST](REST-Service) protocols. Adding a new protocol is a matter to write a more or less simple connector.

Being so small and modular Tiny Container is well suited for embedded systems with limited resources like [Raspberry Pi](https://www.raspberrypi.org/), micro-services or as wrapper to isolate business code from deployment runtimes: applications servers, servlet servers, cloud services or even embed into standalone applications.

Tiny Container is highly modular, its architecture resembling micro-kernel pattern. It has a core from couple classes and container service modules loaded at runtime with standard Java service loader.

Because of Jakarta compliance Tiny Container requires at least Java 11 compatible runtime.

## Business Code Reuse
As a general rule, business code should be as abstract as possible and to deal only with business domain problems. Generally code portability increases with its abstraction degree. All other concerns not directly related to business domain should be resolved by container via Jakarta EE annotations.

Business code reuse is promoted by reducing business services dependencies; in fact one can create a functional backend using only Java SE and Tiny Container services exposed by standard Jakarta EE annotations. Of course for complex applications third party dependencies are required.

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

	public void businessLogic() {}
}
```

Code portability is achieved by using standard Jakarta EE annotations. See [Business Code Portability](Business-Code-Portability) case study.

## Embedded
Tiny Container was not crafted for server side logic only but it can indeed be used as application client container. For that Tiny Container can be embedded into standalone applications that run in Java SE environment. 

Because it is so small it can be distributed in application archive. Business logic from backend can migrate to standalone application with no changes and vice versa. `BusinessService` from above code sample is copied as it is into a console application.

```java
import js.embedded.container.EmbeddedContainer;
import jakarta.inject.Inject;

public class Main {
	public static void main(String... arguments) {
		try (EmbeddedContainer container = EmbeddedContainer.create(new Module())) {
			container.getInstance(Main.class).execute();
		}
	}

	private final BusinessService service;

	@Inject
	private Main(BusinessService service) {
		this.service = service;
	}

	private void execute() {
		service.process();
	}
}	
```

See [Embedded Container](Embedded-Container) for an application sample.

## Services Modularity
Tiny Container intercepts client requests for business services adding configured container services. Except for very few built-in services, all container services are provided by extension modules that can be included on application dependencies list only when needed. Container service modules are loaded at runtime with standard Java service loader.

Tiny Container can also integrate external services using service adapters. For external services business code depends only on adapter API and there is no direct dependency.

![](images/container-services.svg)

For Tiny Container modules description see [container services](Container-Services).

## Server MVC is Dead
All technologies that generates dynamic HTML content on server side, using the well known MVC design, are no more suitable for current client devices - both computers and mobile devices.

Client devices are not dumb anymore, for more than a decade. There is no need to load presentation from server; load content and create presentation customized for device, on the client.

Server side logic should deal only with business logic and persistence, exposed to client devices through API gateways. By far the most suitable protocol for client-server communication is HTTP with data encoded as JSON. 

Tiny Server is aware of this trend and focus itself on backend server logic.

---
Last updated 4/11/2022.