Dependency injection is the only mandatory service that Tiny Container provides, plus two injection related built-in services for managed instance life cycle and eager start-up.

Tiny Container does not provide dependency injection by itself; instead it relies on external injector, that must implement `javax.inject` API. Injector implementation is loaded as Java service.

On the other hand Java does specifies how injection should be used, that is, how to create and inject instances but leaves injector bindings declaration to implementation will.

Anyway, there is an excellent solution implemented by [Google Guice](https://javadoc.io/doc/com.google.inject/guice/latest/com/google/inject/Binder.html) for bindings declaration, that uses a domain specific language - [DSL](https://en.wikipedia.org/wiki/Domain-specific_language).

Tiny Container uses the same DSL but with couple minor extensions and there are actually two options for injector bindings declaration: declarative via XML descriptor and imperative using module classes.