`jakarta.enterprise.context.ApplicationScoped` is a scope annotation used to mark managed classes. Application instances marked with `@ApplicationScoped` annotation are bound to application life cycle; instance are created on the fly then cached and reused as long the application is active.

Deprecated Javax annotation `javax.enterprise.context.ApplicationScoped` is also supported.

This annotation is a JEE compliant alternative for [injector singleton](Singleton-Annotation), useable on web application context. All said on [@Singleton](Singleton-Annotation) description, including life span and life cycle management, applies also to `@ApplicationScoped` annotation.

---

- [Annotations](Annotations)
- [@Singleton](Singleton-Annotation)
- [@SessionScoped](Session-Scoped-Annotation)
- [@RequestScoped](Request-Scoped-Annotation)

Q.E.D
