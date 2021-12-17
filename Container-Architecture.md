Tiny Container architecture is inspired by micro-kernel pattern having a minimalistic core and container services extensions. Core is responsible for container life cycle and extension points handling. All container services - including built-in, are loaded using Java services loader facility.

![](images/container-architecture.svg)

## Container Core

## Built-in Services
Built-in services are mandatory and included into every Tiny Container distributions. Current implementation mandates only managed instances start-up and life cycle.

By default managed instances are created on the fly, when first needed. Anyway, there are services that need to be launched at container start, e.g. services with timer methods. In this case uses [Startup](Startup-Annotation) annotation to ensure instance is created on container start.

Life cycle deals with instance [post-construct](PostConstruct-Annotation) and [pre-destroy](PreDestroy-Annotation).

## Web Services

## Optional Services
All container services, beside the built-in ones, are optional. Application developer is free to choose what the business logic need and to include into project.

## REST
REST access to business services based on JAX-RS annotations.

## MVC
Model View Controller framework for legacy applications.

---

- [Modules](Modules)
- [Third Party Libraries](Third-Party-Libraries)
