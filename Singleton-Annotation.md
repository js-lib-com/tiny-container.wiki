Mark annotation `jakarta.inject.Singleton` is a scope annotation; it indicates to container injector to create only one instance for a particular binding. Singleton instance is created on the fly, then cached and reused, and destroyed at application end.

Deprecated Javax annotation `javax.inject.Singleton` is also supported.

This annotation is a lightweight alternative for JEE [@ApplicationScoped](Application-Scoped-Annotation), useable on console or small web projects without dependencies on container services. All said on `@ApplicationScoped` description, including life span and life cycle management, applies also to `@Singleton` annotation.

---

- [Annotations](Annotations)
- [@ApplicationScoped](Application-Scoped-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)

Last updated 1/9/2022.
