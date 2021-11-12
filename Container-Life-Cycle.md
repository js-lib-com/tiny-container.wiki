Tiny Container architecture resemble micro-kernel pattern being composed from core and container services modules. At its core container is a set of managed classes.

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