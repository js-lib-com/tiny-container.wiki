Container services related to managed instances post processing. Instance processors are registered to container and enacted by managed instance factory. Note that post processing is executed only on newly created instances but not if managed instance is reused from scope factory.

Instance processor may have side effects on given instance, depending on specific implementation. For example logger instance processor does not alter given instance whereas instance fields injection processor does inject fields value, altering instance state.

---

[Managed Class](Managed-Class)
