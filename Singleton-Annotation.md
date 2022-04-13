Mark annotation `jakarta.inject.Singleton` is a scope annotation; it indicates to container injector to create only one instance for a particular binding. Singleton instance is created on the fly, then cached and reused, and destroyed at application end.

Deprecated Javax annotation `javax.inject.Singleton` is also supported.

This annotation is a lightweight alternative for Jakarta EE [@ApplicationScoped](ApplicationScoped-Annotation), useable on console or small web projects without dependencies on container services. All said on `@ApplicationScoped` description, including life span and life cycle management, applies also to `@Singleton` annotation.

---

- [Annotations](Annotations)
- [@ApplicationScoped](ApplicationScoped-Annotation)
- [@SessionScoped](SessionScoped-Annotation)
- [@RequestScoped](RequestScoped-Annotation)

Last updated 1/9/2022.
