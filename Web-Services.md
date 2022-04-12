Tiny Container is primarily designed for backend business services consumed by smart clients like mobile and PWA applications. Clients connect to business services via agreed protocols. Current container version has connector modules for next protocols:
- [HTTP-RMI](HTTP-RMI-Service)
- JSON-RPC
- [REST](REST-Service)
- [REST SSE](REST-SSE-Service)
- Web Sockets

By far the most common data format is JSON but by no means is limited to; there is support for all common web formats...

Server-Sent Events

 
## Web Descriptor

```xml
<web-app>
	<listener>
		<listener-class>js.tiny.container.servlet.TinyContainer</listener-class>
	</listener>

	<servlet>
		<servlet-name>rmi-servlet</servlet-name>
		<servlet-class>js.tiny.container.rmi.HttpRmiServlet</servlet-class>
		<load-on-startup>0</load-on-startup>
	</servlet>
	<servlet>
		<servlet-name>rest-servlet</servlet-name>
		<servlet-class>js.tiny.container.rest.RestServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>rmi-servlet</servlet-name>
		<url-pattern>*.rmi</url-pattern>
	</servlet-mapping>
	<servlet-mapping>
		<servlet-name>rest-servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>
```

## Application
If need a place to store global state one can create an `Application` class and configure to start first using [@ApplicationScoped](ApplicationScoped-Annotation) and zero [@Priority](Priority-Annotation) annotations. And, since Tiny Container ensure reversed destruction order it will be destroyed last.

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

Of course injector binding should be defined into injector configuration module. Since application class is already annotated with `@ApplicationScoped` there is no the need to declare scope using `in` attribute on binding expression.

```xml
<app package="com.business.service">
	<binding bind="Application" />
</app>
```

