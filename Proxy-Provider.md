All scoped instances created by [injector](https://github.com/js-lib-com/api/wiki/Injector-API) have a controlled life span: they are created on the fly when first accessed on the scope bound context, then cached and reused till context is destroyed.

Therefore scoped instances life span are different depending on their scope. Here life spans are listed from widest to narrowest:
1. [@Singleton](Singleton-Annotation) and [@ApplicationScoped](Application-Scoped-Annotation),
2. [@SessionScoped](Session-Scoped-Annotation),
3. [@RequestScoped](Request-Scoped-Annotation).

`@Singleton` and `@ApplicationScoped` have the same life span.

When inject a scoped instance into a client instance we need to consider both instances life span. There are two cases: if client life span is smaller to or equal with injected scoped instance we can use direct injection, otherwise we need to use a proxy provider. The reason is obvious: need to avoid injected instance being destroyed while client instance is still active.

## Direct Injection
Use direct injection when injected instance scope is wider than or equal to client instance. In sample code, `ShoppingCart` has session scope and is injected in a request scoped instance - an instance with wider life span is injected in an instance with smaller life span.

```java
import jakarta.enterprise.context.SessionScoped;

@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}
```

While current request is executing session cannot be invalidated and shopping cart instance remains valid and safe to use directly.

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
If client life span is narrower than injected instance life span we need to use a proxy provider. In sample code we need to inject a shopping cart into business service with application scope. Shopping cart is stored on session so that every user has its own instance.

```java
import jakarta.enterprise.context.SessionScoped;

@SessionScoped
public class ShoppingCart {
	public void addBook(String ISBN) { }
}
```

Instead of injecting shopping cart instance directly we declare a generic provider interface and container's injector knows to inject the proxied provider able to create shopping cart instances. Proxy provider creates and reuses the proper shopping cart instance for every service user. Shopping cart instance obtained in business method should be local, that is, confined to business method block.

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

Q.E.D.
