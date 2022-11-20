Servlet Service deals with Java Servlet integration with Tiny Container services and is mostly for container internals. Anyway, is not forbidden for application de develop custom servlets, when [container services](Container-Services) does not cover a particular need.

```java
public class GitLabWebHookReceiver extends AppServlet {
	private static final long serialVersionUID = 8055807882449907437L;
	private static final Log log = LogFactory.getLog(GitLabWebHookReceiver.class);

	private final WebHookManager manager;

	public GitLabWebHookReceiver() {
		log.trace("GitLabWebHookReceiver()");
		this.manager = new WebHookManager();
	}

	@Override
	protected void handleRequest(RequestContext context) throws IOException, ServletException {
		log.trace("handleRequest(RequestContext)");
		
//		try {
//			manager.handleEvent(context.getRequest());
//		} catch (GitLabApiException e) {
//			// TODO Auto-generated catch block
//			e.printStackTrace();
//		}
		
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
Servlet service is provided by `tiny-servlet` module that need to be included into project compile dependencies.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-servlet</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## References
- [Container Services](Container-Services)

---
