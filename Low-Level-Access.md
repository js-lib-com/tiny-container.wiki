In an ideal world business logic should deal only with business related abstractions and access container services via annotations. If business logic has a need not covered by stock or third party container services one can create custom container services, specific to application.

Anyway, there is the option to access container low level interfaces via injection. This facility comes in two flavors: servlet context that keeps Jakarta EE portability and low level Tiny Container access that breaks business logic portability.

## Servlet Context
Accessing servlet related interfaces is not so bad and is a practice recognized by Jakarta EE specifications. Anyway, this still ties business logic on specific technology, in this case servlets.

Current Tiny Container implementation allows low level access for next interfaces:

| Interface | Scope |
|-----------|-------|
| jakarta.ws.rs.core.SecurityContext | ApplicationScoped |
| javax.servlet.ServletContext | ApplicationScoped |
| javax.servlet.http.HttpServletRequest | RequestScoped |

In sample code we access current HTTP request to obtain remote client IP address. Note that, because business class life time is greater that the life time of the HTTP request we use a provider for injection.

```java
@ApplicationScoped
public class BusinessService {
	@Inject
	private Provider<HttpServletRequest> request;
	
	public void process() {
		String remoteAddr = request.get().getRemoteAddr();
		...
	}
}
```

## Tiny Container
Tiny Container low level access is allowed for completeness and should be used with care. It breaks code portability.

Here are Tiny Container interfaces currently exposed for low level access:

| Interface | Scope |
|-----------|-------|
| js.tiny.container.spi.IContainer | ApplicationScoped |
| js.embedded.container.EmbeddedContainer | ApplicationScoped |
| js.tiny.container.spi.ITinyContainer | ApplicationScoped |
| js.tiny.container.servlet.RequestContext | RequestScoped |
