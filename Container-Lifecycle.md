Tiny Container mediates client access to business services implemented by application, adding dependency injection and cross-cutting services. At code base level business services logic is encapsulated on methods, that are on their part grouped on classes. This tree structure is reflected into the container managed classes and methods.

Tiny Container architecture resemble micro-kernel pattern being composed from core and container services modules. Now, all container services, including injection are loaded from modules.

Injection service is implemented by third party `javax.inject` implementation, for which container provides an adapter.

## Bootstrap
- load class descriptors from application descriptor, from injector modules or annotations discovery,
- create and configure injector adapter which delegates injector implementation,
- load service modules.

![](images/container-life-cycle.png)

## Class Loading
Managed classes are loaded on the fly.

## Destroy
- destroy managed classes,
- unload service modules.

## Classes Interraction
There are two scenarios for those two container types: application embedded container and web container.

For embedded, Tiny Container is a service provider for `AppContainerProvider` interface. Application uses `AppContainer` factory method to load and run provider, implemented by bootstrap class. Boostrap create a new container instance and finalize container configuration. When container is out of scope, autoclose takes care to close container.

![](images/container-life-cycle-classes.png)

Web container implements servlet context listener and its lifecycle is controled by servlet container. For that, context descriptor `web.xml` should declare the listener.

```xml
<web-app>
	<listener>
		<listener-class>js.tiny.container.servlet.TinyContainer</listener-class>
	</listener>
</web-app>
```

On context start, servlet container create a new container instance and execute context initialization that takes care to finalize container configuration via boostrap class. Container is closed on context destroyed.

## Service Dependencies
Services, both business and container, depend on each other creating a dependencies graph. This graph is relevant when create service instances and, maybe more important, when destroy instances. 

![](images/service-dependencies.png)

In order to keep dependencies under control there are some constraints:

- dependencies graph is directed and cannot have circular dependencies,
- container service cannot depend on other services, business nor container services.

Container takes care to destroy instances in the reversed creation order. For that it keeps track of instances creation order by registering an instance provision listener with injector.
