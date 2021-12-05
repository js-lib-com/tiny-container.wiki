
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
@Startup
@Priority(0)
public class Application {
	@PostConstruct
	private void postConstruct() {
		// executed before all other application services
	}

	@PreDestroy
	private void preDestroy() {
		// executed after all other application services
	}
}
```

Of course application should be singleton.

```xml
<app package="com.business.service">
	<binding bind="Application" in="javax.inject.Singleton" />
</module>
```

```java
public class Module extends AbstractModule {
	@Override
	protected void configure() {
		bind(Application.class).in(Singleton.class);
	}
}
```
