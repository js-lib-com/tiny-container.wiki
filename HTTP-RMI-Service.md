Remote access to business methods via HTTP-RMI protocol.

On client side there is a Java dynamic proxy that allows accessing remote methods using member access operator, that is, dot notation.

## Deployment Descriptor

```xml
<web-app>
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

## Form Upload

## Postman

## Project Integration
HTTP-RMI service is provided by `tiny-http-rmi` module and need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-http-rmi</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```

[HTTP-RMI Protocol](HTTP-RMI-Protocol)
