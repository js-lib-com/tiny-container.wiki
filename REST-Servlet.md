Servlet for business services invoked via REST requests. REST request is routed to a managed method that executes business service logic and may return a value. If present, value is serialized back to the client.

In order to enable this servlet it should be declared into deployment descriptor, `web.xml`. REST servlet is always mapped by path, most common `rest` prefix; it never uses extensions.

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

## Request Routing

To execute business service logic, the managed method should be located. Since servlet mapping always uses map by path, this servlet uses `HttpServletRequest#getPathInfo()` to locate REST method. Path info syntax is standard:

```bnf
path-info = ["/" resource] "/" sub-resource ["?" query-string]
```

Resource part identify method declaring class and is optional, in which case default class is used. In this context default class means one without request path. Sub-resource identifies managed method by its request path annotation, `@Path`. Note that if managed method is not annotated with `@Path` its request path is method name converted to dashed case.

For managed method routing this servlet keeps a cache of methods, initialized on the fly on managed class post load, by REST connector. It maps request path info to managed method. When a request is processed a quick lookup identifies the method.

```ascii-art
Class 0        Class 1                 Class i                 Methods Cache
+-----------+  +-----------+           +-----------+           +--------------------+
| method 00 |  | method 10 |    ...    | method i0 |           | key 00 : method 00 |
| method 01 |  | method 11 |           | method i1 |           | key 01 : method 01 | 
| ...       |  | ...       |           | ...       |           | ...                | 
| method 0j |  | method 1k |           | method il |           | key 0j : method 0j |
+-----|-----+  +-----|-----+           +-----|-----+           | key 10 : method 10 |
      |              |                       +---------------> | key 11 : method 11 |
      |              +---------------------------------------> | ...                |
      +------------------------------------------------------> | key 1k : method 1k |
             Servlet                                           | key i0 : method i0 |
             +-----------------------+                         | key i1 : method i1 |
             |  +-------------+      |           +-----+       | ...                |
             |  | path info   +------------------> key +-----> | key il : method il |
             |  +-------------+      |           +-----+       +----------|---------+
             |                       |                                    | 
             |  +---------------+    |                                    |
             |  | method.invoke | <---------------------------------------+
             |  +---------------+    |
             +-----------------------+
```
