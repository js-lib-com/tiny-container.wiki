Remote access to business methods via HTTP-RMI protocol.

On Java clients there is a dynamic proxy that allows accessing remote methods using member access operator, that is, dot notation. This client proxy uses HTTP-RMI protocol to convey class and method names, to serialize invocation arguments and to deserialize returned value, if not void. 

## Deployment Descriptor

```xml
<web-app>
	<servlet>
		<servlet-name>rmi-servlet</servlet-name>
		<servlet-class>com.jslib.container.rmi.HttpRmiServlet</servlet-class>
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
	<scope>runtime</scope>
</dependency>
```

[HTTP-RMI Protocol](HTTP-RMI-Protocol)
