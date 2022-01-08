All scoped instances have a controlled life span: they are created on the fly when first accessed on scope bound context, then cached and reused till context is destroyed.

Therefore scoped instances life span are different depending on their scope. Here life spans are listed from widest to narrowest:
1. [@Singleton](Singleton-Annotation) and [@ApplicationScoped](Application-Scoped-Annotation),
2. [@SessionScoped](Session-Scoped-Annotation),
3. [@RequestScoped](Request-Scoped-Annotation).

