
Anyway, for special use cases, where programmatic control is needed one can sacrifice business code reuse and directly access Tiny Container APIs.

- jakarta.ws.rs.core.SecurityContext
- javax.servlet.ServletContext
- javax.servlet.http.HttpServletRequest

In next hypothetical example one may want to access current HTTP request details, but need to import Tiny Container packages.

```java
import js.tiny.container.spi.IContainer;
import js.tiny.container.servlet.RequestContext;

public class AppService {
	@Inject
	private IContainer container;
	
	public void process() {
		RequestContext request = container.getInstance(RequestContext.class);
		// do something with current request
	}
}
```
