

```xml
<web-app>
	<servlet>
		<servlet-name>rest-servlet</servlet-name>
		<servlet-class>js.tiny.container.rest.RestServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	...
	<servlet-mapping>
		<servlet-name>rest-servlet</servlet-name>
		<url-pattern>/rest/*</url-pattern>
	</servlet-mapping>
</web-app>    
```
