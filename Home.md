# Tiny Container
Tiny Container is a service oriented Servlet extension that allows for reflexive Java methods invocation via HTTP. A remote accessible method is named Net Method. Tiny Container is service based and departs from both JSP technology and MVC architecture: Servlet Container provides only access to static resources whereas Net Methods implement services. Browser based client gets user interface templates, stored as static resources, and inject JSON objects provided by services. Mobile device client uses the very same services but user interface is generated entirely on client.

Tiny Container is the server part of the Web Tiny Framework but can be used independently. Web Tiny Framework acknowledges that today clients are smart enough to render their own user interface. This is indeed true for browser based clients that loads from server only templates not fully described user interfaces. This design is effective in using HTTP network cache, decreasing overall bandwidth consumption: static resources need to be loaded only once, after that client requests reach the server only for services.

Tiny Container is a simple to use and small footprint web applications and web services container. It is modular, based on a set of utility libraries, simplified APIs and reference implementations loaded using standard Java service loader. Tiny Container build can be tailored for embedded system or full web server with small to medium complexity. It is not for enterprise solutions.

Tiny Container is heavily based on Servlet Container - does not try to hide this, and cannot be deployed outside it. For example, HTTP networking and request routing logic is provided by Servlet Container; also declarative container provided security and error pages configuration. This means one should be familiar with Servlet technology in order to use Tiny Container.

```
                                 +---------------------------------------+
                                 | Servlet Container                     | 
       Web Tiny Framework        |                                       |
                                 |           +------------------------+  | 
                                 |           | Tiny Container         |  |          
  +--------------+    Request    |           |        +------------+  |  |         
  | Smart Client +---------------o-----+-----o--------> Net Method ................... Services
  +--------------+    Response   |     |     |        +------------+  |  |      .   
                                 |     |     +------------------------+  |      .
                                 |     |                                 |    Dynamic Resources   
                                 |  +--v---------------+                 |    
                                 |  | Static Resources |                 |    
                                 |  +------------------+                 |
                                 +---------------------------------------+
  
```
  
Tiny Container uses inversion of control and dependency injection and provides declarative services for managed methods. It is implemented as a package that at its core has three classes: `js.container.Container`, `js.container.ManagedClass` and `js.container.ManagedMethod`. Managed classes are in charge with managed instances creation, container takes care of managed instances life span, aka scope, whereas managed methods deal with actual method execution. Container also implements application context interface, `js.core.AppContext`, used by application code to access Tiny Container services.

```
    +-------------------------------------------------------------------+
    | Tiny Container                                                    |
    |                                                                   |   
    |    +------------+                              +---------------+  | 
    |    | AppContext |                          +---> ManagedMethod |  |
    |    +-----^------+       +--------------+   |   +---------------+  |
    |          |          +---> ManagedClass +---+                      |
    |          |          |   +--------------+   |   +---------------+  |
    |    +-----+------+   |                      +---> ManagedMethod |  |
 ---o----> Container  +---+                          +---------------+  |
    |    +------------+   |                                             |
    |                     ~                      +---...                |
    |                     |   +--------------+   |                      |
    |                     +---> ManagedClass +---+                      |
    |                         +--------------+   |                      |
    |                                            ~                      |
    +-------------------------------------------------------------------+
```
  
Here are instance scopes supported by current implementation. Although <code>SESSION</code> is listed, it is actually implemented by subclass.
| Scope | Description |
|-------|-------------|
| APPLICATION | Application level singleton; one instance per application. Once created, instances with APPLICATION scope last for entire application life span and are destroyed just before application exit. |
| THREAD| Thread local storage. When declaring thread is destroyed local storage is freed and THREAD managed instance is garbage collected. |
| LOCAL | Local scope creates always a new instance that last till declaring code block exit. |
| SESSION | Stateful across a single HTTP session. Managed instance is stored on HTTP session attribute; when HTTP session expires, attribute is removed and SESSION managed instance becomes candidate for GC. |
  