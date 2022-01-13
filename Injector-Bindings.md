Dependency injection is the only mandatory service that Tiny Container provides, plus two injection related built-in services for managed instance [life cycle](Life-Cycle-Service) and [eager startup](Startup-Service).

Tiny Container does not provide dependency injection by itself; instead it relies on external injector, that must implement `jakarta.inject` API. Deprecated `javax.inject` package is supported. Injector implementation is loaded by container as Java service.

On the other hand JEE does specifies how injection should be used, that is, how to create and inject instances but leaves injector bindings declaration to implementation will.

Anyway, there is an excellent solution implemented by [Google Guice](https://javadoc.io/doc/com.google.inject/guice/latest/com/google/inject/Binder.html) for bindings declaration, that uses a domain specific language - [DSL](https://en.wikipedia.org/wiki/Domain-specific_language).

Tiny Container uses the same DSL but with couple minor extensions. There are two options for injector bindings declaration: declarative via XML descriptor and imperative using module classes, but both uses exact the same attributes set.

| Attribute | Description |
|-----------|-------------|
| [annotatedWith(Annotation)](#with) | Compatible variant for `with(Annotation)`. |
| [annotatedWith(Class<? extends Annotation>)](#with) | Compatible variant for `with(Class)`. |
| [in(Class<? extends Annotation>)](#in) | Declares the instance life span. When using this attribute, a new `scoped provider` is created that wraps current provider. |
| [instance(T)](#instance) | |
| [named(String)](#with) | Convenient variant for {@link #with(Annotation)} when qualifier annotation is <code>Names.named(name)</code>. |
| [on(String)](#on) | Convenient variant for `on(URI)` using URI string representation. |
| [on(URI)](#on) | |
| [provider(Provider<T>)](#provider) | |
| [provider(ITypedProvider<T>)](#provider) | |
| [service()](#service) | |
| [to(Class<? extends T>)](#to) | Set binding implementation class. |
| [toInstance(T)](#instance) | Compatible variant for {@link #to(Class)}. |
| [toProvider(Provider<T>)](#provider) | Compatible variant for {@link #provider(Provider)}. |
| [with(Annotation)](#with) | Add binding qualifier annotation. Qualifier value is used together with binding type to define instance key. This property is optional with default to null. |
| [with(Class<? extends Annotation>)](#with) | Variant of `with(Annotation)` when type qualifier value is the annotation type itself. |

## in

## instance

## on

## provider

## service

## to
Attribute `to` is used to set implementation class.

```java
bind(IPerson.class).to(Developer.class);
```

```java
@Inject
private IPerson developer;
```

## with
Attribute `with` is used to declare binding type qualifier. Given annotation qualifier should implement hash code and equal as described by [Annotation#hashCode](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html#hashCode--), respective [Annotation#equals](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html#equals-java.lang.Object-).

```java
bind(IPerson.class).with(Names.name("developer").to(Developer.class);
```

The same result, in this particular case of `@Named` qualifier.

```java
bind(IPerson.class).with("developer").to(Developer.class);
```

```java
@Inject
@Named("developer")
private IPerson developer;
```
