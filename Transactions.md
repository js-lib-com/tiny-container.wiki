## Transactions
Container declared transactions are implemented by this class, see ASCII diagram. For this uses service provided by external implementation via `TransactionManager` interface.


1. ContainerProxyHandler invokes createTransaction on TransactionManager
2. TransactionManager creates transaction and transactional resource session
3. TransactionManager returns transaction that contains session instance
4. ContainerProxyHandler stores session on TransactionContext
5. ContainerProxyHandler uses transaction instance to control transaction life cycle
6. ContainerProxyHandler invokes business method
7. business method uses TransactionalContext to retrieve session instance
8. ContainerProxyHandler close transaction and release session from TransactionContext

```
                     +--------------------+  new  +-------------+  new  +---------+
                     | TransactionManager +-------< Transaction +-------< Session |
                     +---------+----------+       +-------------+       +---------+
                               |
                        +------v------+        
                        | Transaction |
                        +-------------+
                        | session     |
                        +------v------+
                               |
                container      |                          TransactionContext  
                +--------------v--------------+  store    +----------------------+
  invoke -------< tx = tm.createTransaction   +-----------> TLS<Session>         |
         <---+  |                             |           +------+------^--------+    
             |  |    instance                 |                  |      |         
             |  |    +----------------------+ |  uses            |      | 
             |  |    | context              <-+------------------+      | 
             |  |    +----------|-----------+ |                         |
             |  |    | method               | |                         |
             |  |    | context.getSession() | |                         |
             |  |    +----------------------+ |                         |
             |  |    | ...                  | |                         | 
             |  |    +----------------------+ |                         |
             |  |                             |                         |
             |  | tx.commit / tx.rollback     |  release                |
             +--+ tx.close                    +-------------------------+
                +-----------------------------+
                ContainerProxyHandler
```