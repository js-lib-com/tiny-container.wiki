This servlet is part of MVC - Model View Controller, module. Tiny Container supports this architecture for legacy application, the recommended paradigm being smart client - server.

This servlet generates web resources dynamically, mostly views based on templates. Usually resources servlet is enacted for web resources requested by nrowser links and forms. This servlet actually invokes controller method that returns the web resource, then serialize that resource back to the client.

In order to enable this servlet it should be declared into deployment descriptor - `web.xml`. Usually resources servlet is mapped to `.xsp` extension but there is no formal requirements for that. XSP name stands for X(HT)ML Server Pages and refers to server generated pages from X(HT)ML templates.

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

Request path for resource retrieval has two major parts: optional controller and resource paths. Extension is ignored but query string is processed. A controller is a managed class annotated with `@Controller` and `controller` from request path is the annotation value attribute. A resource is a managed method from a controller that returns a `Resource` instance and `resource` from request path is the `@RequestPath` annotation value attribute; if resource method has no annotation uses method name converted to dashed case.

```bnf
request-path = ["/" controller] "/" resource ["." extension] ["?" query-string]
controller = < managed class request path >
resource = < managed method request path >
```

This servlet keeps a cache of resource methods mapped to request path. It is lazily loaded by resource connector at this managed class post load. Request handler method, `#handleRequest(RequestContext)` gets a request context that has request path prepared, `RequestContext#getRequestPath()` that is used to route request to resource method. Once method identified its arguments are deserialized from HTTP request. If arguments does not match method signature, resource servlet responds with method not found with status code 404. If method execution fails, sends server error - `HttpServletResponse#sendError(int, String)` with status code 500.

If resource is private and HTTP request is not part of an authorized context this servlet redirect to login page, if container has one defined. If there is not login page performs servlet container authentication via `HttpServletRequest#authenticate(HttpServletResponse)`.

---

- [MVC](MVC-Module)
