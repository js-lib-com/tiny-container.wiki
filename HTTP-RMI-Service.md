Remote access to business methods via HTTP-RMI protocol.

On Java clients there is a dynamic proxy that allows accessing remote methods using member access operator, that is, dot notation. This client proxy uses HTTP-RMI protocol to convey class and method names, to serialize invocation arguments and to deserialize returned value, if not void. 

## Request Routing

## Response Status
| Status Code     | Description |
|-----------------|-------------|
| 200 OK          | Resource method executed successfully and there is value returned. |
| 204 No Content  | Void resource method executed successfully. |
| 400 Bad Request | Resource method parameters are missing or cannot be converted to types required by resource method signature. See [parameters fail](#parameters-fail). |
| 401 Unauthorized | Security constraint does not allow access from current request. |
| 403 Forbidden | Server understood the request but actively refuses to process it; common cause may be Tomcat filtering by remote address. |
| 404 Not Found   | Request path does not map to any resource method or request path variables cannot be converted to types required by resource method signature. See [parameters fail](#parameters-fail). |
| 500 Internal Server Error | Exception on resource method execution. |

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

## References
- [Container Services](Container-Services)
- [HTTP-RMI Protocol](HTTP-RMI-Protocol)
