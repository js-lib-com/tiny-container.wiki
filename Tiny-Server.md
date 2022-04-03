## Benchmark
Compare Tiny Server requests processing time with Tomcat and Jetty. Send HTTP requests to a server running three Docker containers - for each tested web server, with the same WAR. Benchmark was performed from the same server.

```
Benchmark                         Mode  Cnt  Score   Error  Units
RequestProcessingTime.jetty       avgt  100  2.672 ± 0.230  ms/op
RequestProcessingTime.tinyServer  avgt  100  1.479 ± 0.032  ms/op
RequestProcessingTime.tomcat      avgt  100  2.679 ± 0.243  ms/op
```

Disclaimer: Java Microbenchmark Harness - JMH was used simply because it was at hand but for sure HTTP request is not a use case for JHM. Anyway, for macro comparison results are still valid.
