## Container Features

Here is a quick list of services provided by Tiny Container:
  <dl>
    <dt>Declarative implementation binding for managed classes.</dt>
    <dd>Managed class has interface used by caller to invoke methods on managed instance. Managed instance is create by factory instead of new operator. The actual implementation is declared into application descriptor and bound at application start. Implementation bind cannot be hot changed.</dd>
    <dt>Life span management for managed instances, e.g. application, thread or local scope.</dt>
    <dd>A new managed instance can be created at every request or can be reused from a cache, depending on managed class scope. Scope is declared on managed class declaration. New managed instance are created by `js.container.ManagedClass` but life span is controlled by `js.container.Container` class.</dd>
    <dt>External configuration of managed instances from application descriptor.</dt>
    <dd>If a managed instance implements `js.lang.Configurable` interface container takes care to configure it from application descriptor section. Every managed class has an alias into application descriptor that identify configurable section.</dd>
    <dt>Managed life cycle for managed instances with application scopes.</dt>
    <dd>For managed instances implementing `js.lang.ManagedLifeCycle` interface container invokes post-create and pre-destroy methods after managed instance creation, respective before destroying. Managed life cycle is supported only by managed classes with application scope.</dd>
    <dt>Declarative transactions, both mutable and immutable.</dt>
    <dd>A managed class can be marked as transactional, see `js.container.annotation.Transactional` annotation. Container creates a Java Proxy handler and execute managed method inside transaction boundaries.</dd>
    <dt>Dependency injection for fields and constructor parameters.</dt>
    <dd>Current container supports two types of dependency injection: field injection using `js.container.annotation.Inject` annotation and constructor injection. Injected instance should be managed instance on its turn; is not possible to inject POJO instances.</dd>
    <dt>Managed classes static fields initialization from application descriptor.</dt>
    <dd>Inject value objects declared in application descriptor into static fields from managed class implementation. Container uses `js.converter.Converter` to convert string to value type. Of course static field should not be final.</dd>
    <dt>Authenticated remote access to managed methods; authentication occurs at method invocation.</dt>
    <dd>A method annotated with, or owned by a class annotated with `js.container.annotation.Remote` is named net method and is accessible from remote. Remote access is controller by js.container.annotation.Public and `js.container.annotation.Private` annotations. A private net method can be accessed only after authentication.</dd>
    <dt>Declarative asynchronous execution mode for long running logic, executed in separated thread.</dt>
    <dd>If a managed method is annotated with `js.container.annotation.Asynchronous` container creates a separated thread and execute method asynchronously. Asynchronous method should return void.</dd>
    <dt>Method invocation listeners. There are interceptors for before, after and around method invocation.</dt>
    <dd>Invocation listeners provide a naive, but still useful AOP. There is `js.container.annotation.Intercepted` annotation for tagging methods - declaring join points, and related interface to be implemented by interceptors, aka AOP advice. See `js.container.Interceptor` interface for sample usage.</dd>
    <dt>Method instrumentation. Uses `js.container.InvocationMeter` to monitor method invocations.</dt>
    <dd>Every managed method has a meter that updates internal counters about execution time, invocation and exceptions count. Invocation meter interface is used to collect counter values. Instrumentation manager, `js.container.Observer`, collects periodically all managed methods counters and create report on system logger.</dd>
  </dl>