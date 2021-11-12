Tiny Container architecture resemble micro-kernel pattern being composed from core and container services modules. At its core container is a set of managed classes that keep track of declared conta.

Tiny Container mediates client access to business services implemented by application, adding dependency injection and cross-cutting services. At code base level business services logic is encapsulated on methods, that are on their part grouped on classes. This tree structure is reflected into the container managed classes and methods.

![](images/container-life-cycle.png)

## Bootstrap
On container creation:
- load class descriptors from application descriptor, from injector modules or annotations discovery,
- create and configure injector adapter which delegates injector implementation,
- load service modules.

## Destroy
- destroy managed classes,
- unload service modules.

## Class Loading
Managed classes are loaded on the fly.