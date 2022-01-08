All scoped instances have a controlled life span: they are created on the fly when first accessed on scope bound context, then cached and reused till context is destroyed.

Therefore scoped instances life span are different depending on their scope. Here life spans are listed from widest to narrowest:
1. [@Singleton](Singleton-Annotation) and [@ApplicationScoped](Application-Scoped-Annotation),
2. [@SessionScoped](Session-Scoped-Annotation),
3. [@RequestScoped](Request-Scoped-Annotation).

When inject a scoped instance into a client we need to consider both life spans. If client life span is smaller or equal with injected scoped instance life span we can use direct injection, like in example below.

## Direct Injecting
When injecting request scoped instance we need to consider its life span compared with client class life span. Since request scoped life span is the narrowest scope, we always need to use [Proxy Provider](Proxy-Provider), as in example below.

```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class Profile {
	public BookFormat getDefaultBookFormat() { }
}
```

In below sample code, `Profile` is used inside business method `createBook` that is executed by container in the HTTP request thread. Each client executing `createBook` method has its own profile instance.

```java
import jakarta.inject.Provider;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class Service {
	@Inject
	private Provider<Profile> profileProvider;

	@POST
	@Path("shopping/book/{isbn}")
	public void createBook(@PathParam("isbn") String ISBN) {
		Profile profile = profileProvider.get();
		switch(profile.getDefaultBookFormat()) {
		...
	}
}
```

## Proxied Injection
If client life span is narrow than injected instance life span we need to use a proxy provider.

```java

```
