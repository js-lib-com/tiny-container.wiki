Tiny Container is primarily designed for backend business services consumed by smart clients like mobile and PWA applications. Clients connect to business services via agreed protocols. Current container version has connector modules for next protocols:
- [HTTP-RMI](HTTP-RMI-Service)
- [REST](REST-Service)
- JSON-RPC
- [REST SSE](REST-SSE-Service)
- Web Sockets

Web services should be deployed in a Java servlet container like Tomcat or Jetty; a lightweight alternative exists - see [Tiny Server](Tiny-Server) especially useful for micro-services deployed on Docker (or alternatives) container. Supporting Jakarta EE services provided by Tiny Container are included into servlet container libraries.
 
## Business Logic
Creating business logic is as simple as creating POJO classes and interfaces annotated with, usually Jakarta EE, annotations. For business code portability is recommended to always stick with standard Jakarta EE annotations. Anyway, custom annotations are supported. See [annotations](Annotations) for a list off stock annotations supported by Tiny Container.

Tiny Container discovers the annotations on the runtime and enact them at specific points from container logic flow.

Here is a sample business interface configured for remote access. This interface could be injected using [@EJB](EJB-Annotation) annotation into a client business class from a different container.

```java
@Remote
@RolesAllowed("admin")
public interface IBusinessServiceRemote {
	void businessLogic();
}
```

An here a singleton implementation configured for eager startup. We can note an environment variable injected into `name` field and an AppWorker instance injected into `worker` field. Implementation instance is configured for managed construct and destroy and a has local method - not exposed remotely, executed asynchronously. 

Also there is a timer method configured with a calendar schedule. Because of this timer method instance should have eager startup. 

```java
@ApplicationScoped
@Startup
public class BusinessService implements IBusinessServiceRemote {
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

All business classes should be declared on injection [binding descriptor](#Bindings-Descriptor).

## Application
If need a place to store global state one can create an `Application` class and configure it to start first using [@ApplicationScoped](ApplicationScoped-Annotation) and zero [@Priority](Priority-Annotation) annotations. And, since Tiny Container ensure reversed destruction order it will be destroyed last.

```java
@ApplicationScoped
@Startup
@Priority(0)
public class Application {
	@PostConstruct
	private void postConstruct() {
		// executed before all other managed classes
	}

	@PreDestroy
	private void preDestroy() {
		// executed after all other managed classes
	}
}
```

Of course application class should be declared on injector [binding descriptor](#Bindings-Descriptor).

## Project Integration
HTTP-RMI service is provided by [HTTP-RMI](HTTP-RMI-Service) module and need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-http-rmi</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

REST service is provided by [REST](REST-Service) module that need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-rest</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## Bindings Descriptor
All classes managed by injector should be declared on bindings descriptor file. Tiny Container searches first for `WEB-INF/app.xml` file and if fail tries to load `app/xml` from Java resources. If no binding descriptor found Tiny Container is started empty - not very useful, isn't it?!

For our example bindings descriptor looks like below. Both binding has scope annotation and there is no need to use [in](Injector-Bindings-DSL#in) attribute for scope declaration.

```xml
<app package="com.business.service">
	<binding bind="Application" />
	<binding bind="IBusinessServiceRemote" to="BusinessService" />
</app>
```

See [injector bindings](Container-Injector#Bindings-Configuration) for details.

## Deployment Descriptor
Deployment descriptor - standard `WEB-INF/web.xml` file, should declare servlet context listener, used to integrate Tiny Container life cycle, and desired connector servlets with their respective URL mappings.

All web services, no mater which connector choose to use, should declare Tiny Container listener. This is true even if web service is a timer processor that does not exposes any service interface - therefore has no connector declared. Otherwise Tiny Container is not started and no business class is instantiated.

```xml
<web-app>
	<listener>
		<listener-class>com.jslib.container.servlet.TinyContainer</listener-class>
	</listener>
</web-app>
```

If [HTTP-RMI](HTTP-RMI-Service) connector is used declare HttpRmiServlet servlet and its URL mapping. Usually requests for HTTP-RMI servlet has `.rmi` extension.

```xml
	<servlet>
		<servlet-name>rmi-servlet</servlet-name>
		<servlet-class>com.jslib.container.rmi.HttpRmiServlet</servlet-class>
		<load-on-startup>0</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>rmi-servlet</servlet-name>
		<url-pattern>*.rmi</url-pattern>
	</servlet-mapping>
```

If [REST](REST-Service) connector is used declare RestServlet servlet and its URL mapping. Usually all requests starting with `/rest/` are routed to REST servlet.

```xml
	<servlet>
		<servlet-name>rest-servlet</servlet-name>
		<servlet-class>com.jslib.container.rest.RestServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>rest-servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
```

---
Last updated 4/12/2022
