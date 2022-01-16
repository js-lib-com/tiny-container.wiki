Tiny Container is primarily designed for back end business services consumed by smart clients like mobile and PWA applications. Clients connect to business services via agreed protocols. Current container version has built-in support next protocols:
- HTTP-RMI
- REST
- Web Sockets

By far the most common data format is JSON but by no means is limited to; there is support for all common web formats...

Server-Sent Events

 

```xml
<web-app>
	<listener>
		<listener-class>js.tiny.container.servlet.TinyContainer</listener-class>
	</listener>

	<servlet>
		<servlet-name>rmi-servlet</servlet-name>
		<servlet-class>js.tiny.container.net.HttpRmiServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>rmi-servlet</servlet-name>
		<url-pattern>*.rmi</url-pattern>
	</servlet-mapping>
</web-app>
```


## Application
If need a place to store global state one can create an `Application` class and configure to start first using [@Singleton](Singleton-Annotation) and zero [@Priority](Priority-Annotation) annotations. And, since Tiny Container ensure reversed destruction order it will be destroyed last.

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

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Application.class);
	}
}
```

The same goes for injector configuration using XML descriptor - see Injector Bindings for details.

```xml
<app package="com.business.service">
	<binding bind="Application" />
</app>
```

