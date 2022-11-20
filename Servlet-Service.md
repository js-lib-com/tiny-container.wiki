Servlet Service deals with Java Servlet integration with Tiny Container services and is mostly for container internals. It provides servlet base class `com.jslib.container.servlet.AppServlet`, access to container instance via inherited `getContainer()` method, and support classes for HTTP marshaling.

Anyway, is not forbidden for application de develop custom servlets, when [container services](Container-Services) does not cover a particular need. For that only need to extend servlet base class and override request handler. Here is an example of a servlet that dumps HTTP request to application logger.

```java
public class RequestDumpServlet extends AppServlet {
	private static final long serialVersionUID = 8055807882449907437L;
	private static final Log log = LogFactory.getLog(RequestDumpServlet.class);

	@Override
	protected void handleRequest(RequestContext context) throws IOException, ServletException {
		HttpServletRequest r = context.getRequest();

		log.debug("RemoteAddr: %s", r.getRemoteAddr());
		log.debug("RemotePort: %s", r.getRemotePort());
		log.debug("Method: %s", r.getMethod());
		log.debug("RequestURI: %s", r.getRequestURI());
		log.debug("QueryString: %s", r.getQueryString());

		Enumeration<String> headerNames = r.getHeaderNames();
		if (headerNames != null) {
			while (headerNames.hasMoreElements()) {
				String headerName = headerNames.nextElement();
				log.debug("%s: %s", headerName, r.getHeader(headerName));
			}
		}

		String body = Strings.load(r.getReader());
		log.debug(body);
	}
}
```

## Project Integration
Servlet service is provided by `tiny-servlet` module that need to be included into project compile dependencies. All other dependencies on servlet API, core libraries and container services are included automatically. 

Note that current container uses `jakarta.servlet` packages and that need at least Tomcat 10.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-servlet</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## Deployment Descriptor
For our demo, all HTTP requests must be routed to `com.jslib.demo.dump.RequestDumpServlet` servlet. For this need to declare the servlet on application deployment descriptor, __web.xml__. For servlet mapping use URL pattern `/*` to match all requests. 

```xml
<web-app>
	<servlet>
		<servlet-name>dump-servlet</servlet-name>
		<servlet-class>com.jslib.demo.dump.RequestDumpServlet</servlet-class>
	</servlet>

	<servlet-mapping>
		<servlet-name>dump-servlet</servlet-name>
		<url-pattern>/*</url-pattern>
	</servlet-mapping>
</web-app>
```

## References
- [Container Services](Container-Services)

---
Last updated 4/13/2022
