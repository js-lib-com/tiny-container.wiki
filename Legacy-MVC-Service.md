Model View Controller framework for legacy applications. Tiny Container supports this architecture for legacy application, the recommended paradigm being smart client - server.

## Deployment Descriptor
MVC requests are processed by `js.tiny.container.mvc.ResourceServlet` that should be declared on deployment descriptor.

```xml
<web-app>
	<servlet>
		<servlet-name>mvc-servlet</servlet-name>
		<servlet-class>js.tiny.container.mvc.ResourceServlet</servlet-class>
		<init-param>
			<param-name>js.tiny.container.mvc.login</param-name>
			<param-value>login.htm</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>mvc-servlet</servlet-name>
		<url-pattern>*.xsp</url-pattern>
	</servlet-mapping>
</web-app>
```

Usually MVC servlet is mapped by extension `*.xsp`, where XSP stands for Extensible Server Pages.

## Project Integration
Legacy MVC service is provided by tiny-mvc module and need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-mvc</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

- [MVC Resource Servlet](MVC-Resource-Servlet)
