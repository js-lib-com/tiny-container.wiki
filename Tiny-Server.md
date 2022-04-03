## Benchmark
Compare Tiny Server requests processing time with Tomcat and Jetty. Send HTTP requests to a server running three Docker containers - for each tested web server, with the same WAR. Network connection is relatively slow.

```
Benchmark                         Mode  Cnt   Score   Error  Units
RequestProcessingTime.jetty       avgt   20  38.491 ▒ 0.057  ms/op
RequestProcessingTime.tinyServer  avgt   20  38.940 ▒ 1.140  ms/op
RequestProcessingTime.tomcat      avgt   20  38.445 ▒ 0.090  ms/op
```

Disclaimer: Java Microbenchmark Harness - JMH was used simply because it was handy but for sure HTTP request is not a use case for JHM. Anyway, for macro comparison results are still valid.