Annotation `jakarta.ejb.Remote` is used by [Web Services](Web-Services) to declare a managed class remotely accessible. Since Tiny Container uses `@Remote` as a mark annotation its value is ignored. 

`@Remote` annotation is accompanied by security related annotations cu actually grant access: [@DenyAll](DenyAll-Annotation), [@PermitAll](PermitAll-Annotation) and [@RolesAllowed](RolesAllowed-Annotation). 

```java
@Remote
public class IService {
}
```

## References
- [Web Services](Web-Services)
- [HTTP-RMI Service](HTTP-RMI-Service)
- [REST Service](REST-Service)
- [DenyAll Annotation](DenyAll-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)
- [RolesAllowed Annotation](RolesAllowed-Annotation)
- [Annotations](Annotations)

---
