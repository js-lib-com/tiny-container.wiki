This servlet is part of MVC - Model View Controller, module. Tiny Container supports this architecture for legacy application, the recommended paradigm being client - server.

Servlet implementation for resources generated dynamically, mostly views based on templates. Usually resources servlet is enacted for web resources requested by links and forms. This servlet actually invokes controller method that returns the `Resource`, then serialize that resource back to client.

In order to enable this servlet it should be declared into deployment descriptor. Usually resources servlet is mapped to `.xsp` extension but there is no formal requirements for that. XSP name stands for X(HT)ML Server Pages and refers to server generated pages from X(HT)ML templates.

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

Request path for resource retrieval has two major parts: optional controller and resource paths. Extension is ignored but query string is processed. A controller is a managed class annotated with `@Controller` and `controller` from request path is {@link IManagedClass#getRequestPath()}. A resource is a managed method from a controller that returns a {@link Resource} and <code>resource</code> from request path is {@link IManagedMethod#getRequestPath()}.

```bnf
request-path = ["/" controller] "/" resource ["." extension] ["?" query-string]
controller = < managed class request path >
resource = < managed method request path >
```

This servlet keeps a pool of resource methods mapped to request path, {@link #resourceMethods}. It is eagerly loaded at this servlet initialization. Request handler method, {@link #handleRequest(RequestContext)} gets a request context that has request path prepared, {@link RequestContext#getRequestPath()} that is used to route request to resource method. Once method identified its arguments are deserialized from HTTP request. If arguments does not match method signature, resource servlet responds with method not found with status code 404. If method execution fails, sends server error - {@link HttpServletResponse#sendError(int, String)} with status code 500.

If resource is private and HTTP request is not part of an authorized context this servlet redirect to login page, if container has one defined, see {@link IContainer#getLoginPage()}. If there is not login page performs servlet container authentication via {@link HttpServletRequest#authenticate(HttpServletResponse)}.
