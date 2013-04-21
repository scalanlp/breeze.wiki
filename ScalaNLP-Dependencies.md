Though there are a number of related but separate ScalaNLP projects, we'd like to have some reasonably common core of dependencies for various needs. Here's a list for our own reference of dependencies to be used across ScalaNLP.

At this stage, this is a HashMap that may have collisions, and that's okay -- we can discuss and sort out any duplication if we feel it is necessary.

- Option parsing: [scallop](https://github.com/Rogach/scallop)
- Logging: [ScalaLogging](https://github.com/typesafehub/scalalogging)
- Testing: [ScalaTest](http://www.scalatest.org/) 
- Configuration: Typesafe's [config](https://github.com/typesafehub/config)
- JVM-based BLAS: [netlib-java](https://github.com/fommil/netlib-java/)
   - can all be nativized but it's a pain.
- Native BLAS: [jblas](http://mikiobraun.github.io/jblas/)
- csv: [opencsv](http://opencsv.sourceforge.net/)


- 