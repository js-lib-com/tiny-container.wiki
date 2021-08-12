## Instance Scope
Here are instance scopes supported by current implementation. Although <code>SESSION</code> is listed, it is actually implemented by subclass.

| Scope | Description |
|-------|-------------|
| APPLICATION | Application level singleton; one instance per application. Once created, instances with APPLICATION scope last for entire application life span and are destroyed just before application exit. |
| THREAD| Thread local storage. When declaring thread is destroyed local storage is freed and THREAD managed instance is garbage collected. |
| LOCAL | Local scope creates always a new instance that last till declaring code block exit. |
| SESSION | Stateful across a single HTTP session. Managed instance is stored on HTTP session attribute; when HTTP session expires, attribute is removed and SESSION managed instance becomes candidate for GC. |
