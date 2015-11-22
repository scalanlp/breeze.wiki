Breeze is a generic, clean and powerful **[Scala](http://www.scala-lang.org/) numerical processing library** patterned after [NumPy](http://www.numpy.org/), [Matlab](http://en.wikipedia.org/wiki/MATLAB) and [R](http://www.r-project.org/) and licensed under [Apache Public License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html). Breeze, the successor to Scalala, provides dense linear algebra, numerical routines, optimization, random number generators and signal processing among others. The latest release is **0.11.2** and the current version is 0.12-SNAPSHOT. The minimum Scala version is 2.11.1 for the 2.11.x series and 2.10.3 for the 2.10.x series

Breeze is a part of [[ScalaNLP project]], a scientific computing platform for [Scala](http://www.scala-lang.org/). Other modules are [Epic](https://github.com/dlwh/epic) (Natural Language Processing and Structured Prediction), [Puck](https://github.com/dlwh/puck) (A GPU-based Natural Language Parser) and [Junto](https://github.com/scalanlp/junto) (label propagation).

Discuss and get help on our [mailing list](https://groups.google.com/forum/#!forum/scala-breeze) or StackOverflow questions using [scala-breeze](http://stackoverflow.com/questions/tagged/scala-breeze) tag. [[Want to contribute?|Contribution]]

## Documentation

* [[Fast Installation|Home#fast-installation]], below
* A [[Linear Algebra Cheat Sheet]] for people who know matlab or numpy, or for people who just want a quick reference
* A [[Signal Processing Cheat Sheet]]
* A somewhat dated, incomplete [[Quickstart]] guide
* A guide to [[UFuncs|Universal-Functions]], including how to [make UFuncs work with custom datatypes](https://github.com/scalanlp/breeze/wiki/Universal-Functions#enabling-ufuncs-for-your-collection-type)

## Fast Installation

Install Breeze in two shakes using sbt or see [other installation ways](https://github.com/scalanlp/breeze/wiki/!Quickstart#installation):

```scala
$ sbt
set libraryDependencies += "org.scalanlp" % "breeze_2.11" % "0.11.2"
set resolvers += "Sonatype Releases" at "https://oss.sonatype.org/content/repositories/releases/"
set scalaVersion := "2.11.6"
console
```

Once you have Breeze installed, see our [[quickstart]] and [this introduction](http://darrenjw.wordpress.com/2013/12/30/brief-introduction-to-scala-and-breeze-for-statistical-computing/)!