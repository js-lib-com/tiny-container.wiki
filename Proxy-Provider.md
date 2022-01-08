All scoped instances created by [injector](https://github.com/js-lib-com/api/wiki/Injector-API) have a controlled life span: they are created on the fly when first accessed on the scope bound context, then cached and reused till context is destroyed.

Therefore scoped instances life span are different depending on their scope. Here life spans are listed from widest to narrowest:
1. [@Singleton](Singleton-Annotation) and [@ApplicationScoped](Application-Scoped-Annotation),
2. [@SessionScoped](Session-Scoped-Annotation),
3. [@RequestScoped](Request-Scoped-Annotation).

`@Singleton` and `@ApplicationScoped` have the same life span.

When inject a scoped instance into a client instance we need to consider both instances life span. There are two cases: if client life span is smaller to or equal with injected scoped instance we can use direct injection, otherwise we need to use a proxy provider. The reason is obvious: need to avoid injected instance being destroyed while client instance is still active.

## Direct Injection
Use direct injection when injected instance scope is wider than or equal to client instance. In sample code, `ShoppingCart` has session scope and is injected in a request scoped instance. While current request is executing session cannot be invalidated and shopping cart instance remains valid and safe to use directly.

```java
import jakarta.enterprise.context.SessionScoped;

@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}
```

In below sample code, `Profile` is used inside business method `createBook` that is executed by container in the HTTP request thread. Each client executing `createBook` method has its own profile instance.

```java
import jakarta.enterprise.context.RequestScoped;

@RequestScoped
public class Service {
	@Inject
	private ShoppingCart shoppingCart;

	@POST
	@Path("shopping/book/{isbn}")
	public void buyBook(@PathParam("isbn") String ISBN) {
		shoppingCart.addBook(ISBN);
		...
	}
}
```

## Proxied Injection
If client life span is narrow than injected instance life span we need to use a proxy provider.

```java
import jakarta.enterprise.context.SessionScoped;

@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}
```

In below sample code, `Profile` is used inside business method `createBook` that is executed by container in the HTTP request thread. Each client executing `createBook` method has its own profile instance.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Provider;

@ApplicationScoped
public class Service {
	@Inject
	private Provider<ShoppingCart> shoppingCartProvider;

	@POST
	@Path("shopping/book/{isbn}")
	public void buyBook(@PathParam("isbn") String ISBN) {
		ShoppingCart shoppingCart = shoppingCartProvider.get();
		shoppingCart.addBook(ISBN);
		...
	}
}
```
