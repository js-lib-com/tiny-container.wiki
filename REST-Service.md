REST access to business services based on JAX-RS annotations. This module implementations a subset of the [JSR 370](https://jcp.org/en/jsr/detail?id=370) specification, but still useable in production. 

## Deployment Descriptor

```xml
<web-app>
	<servlet>
		<servlet-name>rest-servlet</servlet-name>
		<servlet-class>js.tiny.container.rest.RestServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>rest-servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>    
```

For REST servlet mapping we cannot use extension like `*.rmi` because REST protocol by design does not have file extensions. The only option we left is path selector and usually it is `/rest/*`, meaning that all requests starting with `rest` are routed to REST servlet.

## Project Integration
REST service is provided by `tiny-rest` module that need to be included into project runtime dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-rest</artifactId>
	<version>1.3.2</version>
	<scope>provided</scope>
</dependency>
```
