Container's injector has a set of bindings that map instance key to its provider. Instance key is a qualified type - a qualified type is an Java type, lets named it `I`, with an optional `jakarta.inject.Qualifier` annotation, used to identify the instance to create. `jakarta.inject.Provider<T>` is the factory that creates that instance of type `T`, that should be assignable to `I`.

The injector within the container has a collection of bindings that associate an instance key with its respective provider. The instance key is a qualified type in Java, denoted by type I along with an optional `jakarta.inject.Qualifier` annotation. This key serves to uniquely identify the instance that is to be generated. The `jakarta.inject.Provider<T>` serves as a factory responsible for creating the instance of type T, which must be assignable to I.

Be it a person interface and an specialized class, developer. 

```java
public interface IPerson {}
public class Developer implements IPerson {}
```

Next binding declaration maps the person interface annotated with `developer` name to a `Provider<Developer>`, able to create instances of developer class.
 
```java
bind(IPerson.class).with("developer").to(Developer.class);
```

Next field dependency injection identifies instance key as being the person interface annotated with `developer` name and, based on above binding definition, uses `Provider<Developer>` to create a developer instance and assign to the field.

```java
@Inject
@Named("developer")
private IPerson developer;
```

## Bindings Syntax
Jakarta EE specifications deals only with injection usage, that is, how to inject instances but leaves injector bindings declaration to implementation will.

Anyway, there is an excellent solution implemented by [Google Guice](https://javadoc.io/doc/com.google.inject/guice/latest/com/google/inject/Binder.html) for bindings declaration, that uses a domain specific language - [DSL](https://en.wikipedia.org/wiki/Domain-specific_language).

Tiny Container uses the same DSL but with couple minor extensions. A binding expression is a sequence of keywords named attributes. It always starts with instance key declared with [bind(Class&lt;T&gt;)](#bind) attribute, optionally followed by [with(Annotation)](#with). The rest of expression declares the provider.

There are two methods to declare bindings: programmatic configuration module and declarative XML descriptor. Both uses the same attributes, in the same order and with the same semantic.

| Attribute | Description |
|-----------|-------------|
| [annotatedWith(Annotation)](#with) | Guice compatible variant for [with(Annotation)](#with). |
| [annotatedWith(Class<? extends Annotation>)](#with) | Guice compatible variant for [with(Class<? extends Annotation>)](#with). |
| [bind(Class&lt;T&gt;)](#bind) | Starts binding expression for an instance of type `T`. |
| [in(Class<? extends Annotation>)](#in) | Declares or override the instance scope and implicit instance life span. |
| [instance(T)](#instance) | Bind instance. Instance is created by application and is not managed by injector. |
| [named(String)](#with) | Convenient variant for [with(Annotation)](#with) when qualifier annotation is [@Named](Named-Annotation). |
| [on(String)](#on) | Convenient variant for [on(URI)](#on) using URI string representation. |
| [on(URI)](#on) | Bind a remote interface via HTTP-RMI protocol found at specified URL. |
| [provider(Provider&lt;T&gt;)](#provider) | Bind a provider instance responsible for instance creation. |
| [provider(ITypedProvider&lt;T&gt;)](#provider) | Variant for [provider(Provider<T>)](#provider) when provider implements `ITypedProvider` interface. |
| [service()](#service) | Declare binding as a service loaded by Java service loader facility. |
| [to(Class<? extends T>)](#to) | Set binding implementation class. |
| [toInstance(T)](#instance) | Guice compatible variant for [to(Class<? extends T>)](#to). |
| [toProvider(Provider&lt;T&gt;)](#provider) | Guice compatible variant for [provider(Provider<T>)](#provider). |
| [with(Annotation)](#with) | Add binding qualifier annotation. Qualifier value is used together with binding type to define instance key. This property is optional with default to null. |
| [with(Class<? extends Annotation>)](#with) | Variant of [with(Annotation)](#with) when type qualifier value is the annotation type itself. |

The rest of this article focuses on attributes description. Examples use configuration module syntax; XML descriptor is similar. For example,

```java
bind(IPerson.class).with("developer").to(Developer.class);
```

becomes

```xml
<binding bind="IPerson" with="developer" to="Developer" />
```
See [Bindings Configuration](Container-Injector#Bindings-Configuration) for syntax particularities.

## bind
Starts a new binding expression. A binding expression always starts with instance key declared by this attribute, optionally followed by [with(Annotation)](#with) attribute.

Bind person interface, annotated with `developer` name to `Provider<Developer>`.

```java
bind(IPerson.class).with("developer").to(Developer.class);

@Inject
@Named("developer")
private IPerson developer;
```

A valid binding expression can be declared with only this attribute.

```java
bind(Developer.class);

@Inject
private Developer developer;
```

This attribute supports both interfaces and classes. Anyway, if type is interface binding expression should contain [to(Class<? extends T>)](#to) attribute, to declare the concrete class to instantiate.

## in
This attribute deals with instance scope declaration. Usually scope is declared on types, classes or interfaces. See [Instance Scopes](Container-Injector#Instance-Scopes).

```java
@ApplicationScoped
public class Service {
}
```

When create binding, binding builder extracts the type scope annotation and configures binding accordingly.

Anyway, for third party types without scope annotation, we should declare the scope on binding definition using `in` attribute. Also scope override is allowed: if type has scope annotation binding scope takes precedence.

In next binding expression `in` attribute is not necessary since `Service` class is already annotated.

```java
bind(Service.class).in(ApplicationScoped.class);
```

When processing scope, bindings builder creates a new `scoped provider` that wraps the current provider.

```java
@Inject
private Service service;
```

Injector creates a new service instance with application scope - based on `Service` class annotation, and assign it to the field. If service instance was already created, reuse it from cache.

If exists, scope declaration using `in` attribute must be the last into binding expression.

## instance
Bind and instance created by application. Instance is not managed by injector, therefore cannot benefit from container services. For example, we can declare application global locale.

```java
bind(Locale.class).instance(Locale.forLanguageTag("ro-RO"));
```

Anywhere locale is injected will have the value declared on binding configuration. To change locale on entire application is enough to change locale bindings.

```java
@Inject
private Locale locale;
```

## on
Bind a remote implementation found at specified URL, to local interface, via HTTP-RMI protocol. URL can be specified as a `java.net.URI` or string value.

Type for [bind(Class&lt;T&gt;)](#bind) attribute must be an interface.

```java
bind(IWikipediaAPI.class).on("https://api.kids-cademy.com/wikipedia");

@Inject
private IWikipediaAPI wikipediaAPI;
```

Injector will create a Java proxy for binding interface, proxy that knows HTTP-RMI connected to provided URL. A new proxy instance is created for every injection point. If want to reuse created instance, this attribute can be followed by [in(Class<? extends Annotation>)](#in) attribute.

```java
bind(IWikipediaAPI.class).on("https://api.kids-cademy.com/wikipedia").in(ApplicationScoped.class);
```

## provider
Bind a custom provider instance in charge with instance creation. Binding builder knows to create build-in providers using binging expression attributes. 

If built-in providers does not cover the needs one can create custom provider class by implementing `jakarta.inject.Provider<T>` interface. Anyway, the usual way is to use lambda expression.

```java
bind(Locale.class).provider(() -> Locale.forLanguageTag("ro-RO"));

@Inject
private Locale locale;
```

A new instance is created for every injection point. If want to reuse created instance, this attribute can be followed by [in(Class<? extends Annotation>)](#in) attribute.

```java
bind(Locale.class).provider(() -> Locale.forLanguageTag("ro-RO")).in(ApplicationScoped.class);
```

## service
Declare binding for a standard Java service. Injector will search runtime libraries for a service declared on `META-INF/services` and instantiate it using Java service loader facility. Type for [bind(Class&lt;T&gt;)](#bind) attribute must be an interface.

```java
bind(IProcessor.class).service(true);

@Inject
private IProcessor processor;
```

Remember that Java service loader creates a new service instance every time is invoked. If want to reuse created service instance, this attribute can be followed by [in(Class<? extends Annotation>)](#in) attribute.

```java
bind(IProcessor.class).service(true).in(ApplicationScoped.class);
```

## to
Declare the concrete instance class that should be created by provider for this particular binding expression. This attribute is necessary only if [bind(Class&lt;T&gt;)](#bind) attribute does not already declare the instance concrete type.

```java
bind(IPerson.class).to(Developer.class);

@Inject
private IPerson developer;
```

On next binding expression `to` attribute is not necessary but does not harm. It bounds `Developer` class to itself.

```java
bind(Developer.class).to(Developer.class);
```

This attribute can be followed by [in(Class<? extends Annotation>)](#in) if want to declare the instance scope.

```java
bind(IPerson.class).to(Developer.class).in(ApplicationScoped.class);
```

## with
Attribute `with` is used to declare binding type qualifier. Given annotation qualifier should implement hash code and equal as described by [Annotation#hashCode](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html#hashCode--), respective [Annotation#equals](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/Annotation.html#equals-java.lang.Object-).

```java
bind(IPerson.class).with(Names.name("developer")).to(Developer.class);
```

The same result, in this particular case of `@Named` qualifier.

```java
bind(IPerson.class).with("developer").to(Developer.class);
```

When binding has qualifier declared, injection point should also declare it. Otherwise binding is not found or may found a wrong one.

```java
@Inject
@Named("developer")
private IPerson developer;
```

---
Last updated 1/14/2022.
