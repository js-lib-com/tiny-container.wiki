## Benchmark
Compare Tiny Server requests processing time with Tomcat and Jetty. Send HTTP requests to a server running three Docker containers - for each tested web server, with the same WAR. Benchmark was performed from the same server.

```
Benchmark                         Mode  Cnt  Score   Error  Units
RequestProcessingTime.jetty       avgt  100  2.672 ± 0.230  ms/op
RequestProcessingTime.tinyServer  avgt  100  1.479 ± 0.032  ms/op
RequestProcessingTime.tomcat      avgt  100  2.679 ± 0.243  ms/op
```

Disclaimer: Java Microbenchmark Harness - JMH was used simply because it was at hand but for sure HTTP request is not a use case for JHM. Anyway, for macro comparison results are still valid.

```
Result "js.tiny.server.bench.RequestProcessingTime.jetty":
  2.672 ±(99.9%) 0.230 ms/op [Average]
  (min, avg, max) = (1.769, 2.672, 3.971), stdev = 0.679
  CI (99.9%): [2.442, 2.903] (assumes normal distribution)
```

```
Result "js.tiny.server.bench.RequestProcessingTime.tinyServer":
  1.479 ±(99.9%) 0.032 ms/op [Average]
  (min, avg, max) = (1.425, 1.479, 2.373), stdev = 0.093
  CI (99.9%): [1.447, 1.510] (assumes normal distribution)
```

```
Result "js.tiny.server.bench.RequestProcessingTime.tomcat":
  2.679 ±(99.9%) 0.243 ms/op [Average]
  (min, avg, max) = (1.726, 2.679, 3.991), stdev = 0.716
  CI (99.9%): [2.436, 2.922] (assumes normal distribution)
```
