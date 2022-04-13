
## Servlet Context
Low level access is granted to next interfaces:
- jakarta.ws.rs.core.SecurityContext
- javax.servlet.ServletContext
- javax.servlet.http.HttpServletRequest

```java
import javax.servlet.http.HttpServletRequest;
import jakarta.inject.Inject;
import jakarta.inject.Provider;

public class BusinessService {
	@Inject
	private Provider<HttpServletRequest> request;
	
	public void process() {
		String remoteAddr = request.get().getRemoteAddr();
		// do something with remote address
	}
}
```

## Tiny Container
