
```xml
<web-app>
	<servlet>
		<servlet-name>xsp-servlet</servlet-name>
		<servlet-class>js.tiny.container.mvc.ResourceServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	...
	<servlet-mapping>
		<servlet-name>xsp-servlet</servlet-name>
		<url-pattern>*.xsp</url-pattern>
	</servlet-mapping>
</web-app>
```
