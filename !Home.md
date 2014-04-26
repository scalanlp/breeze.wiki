Breeze is a generic, clean and powerful **[Scala](http://www.scala-lang.org/) numerical processing library** patterned after [NumPy](http://www.numpy.org/), [Matlab](http://en.wikipedia.org/wiki/MATLAB) and [R](http://www.r-project.org/) and licensed under [Apache Public License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html). Breeze, previously known as **Scalala**, provides dense linear algebra, numerical routines, optimization, random number generators and signal processing among others. The latest release is **0.7** and the current version is 0.8-SNAPSHOT. The minimum Scala version is 2.10.3. 

Breeze is a part of [[ScalaNLP project]], a scientific computing platform for [Scala](http://www.scala-lang.org/). Other modules are [Breeze-viz](https://github.com/scalanlp/breeze-viz) (visualization library), [Nak](https://github.com/scalanlp/nak) (machine learning), [Chalk](https://github.com/scalanlp/chalk) (natural language processing), [Epic](https://github.com/dlwh/epic) (Parsing and Structured Prediction) and [Junto](https://github.com/scalanlp/junto) (label propagation).

Discuss and get help on our [mailing list](https://groups.google.com/forum/#!forum/scala-breeze) or StackOverflow questions using [scala-breeze](http://stackoverflow.com/questions/tagged/scala-breeze) tag. See our [documentation](https://github.com/scalanlp/breeze/wiki/_pages). [[Want to contribute?|Contribution]]

## See Breeze in action!

Install Breeze in two shakes using sbt or see [other installation ways](https://github.com/scalanlp/breeze/wiki/!Quickstart#installation):

```scala
sbt
set libraryDependencies ++= Seq("org.scalanlp" % "breeze_2.10" % "0.7")
set libraryDependencies ++= Seq("org.scalanlp" % "breeze-natives_2.10" % "0.7")
set resolvers ++= Seq("Sonatype Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots/")
set resolvers ++= Seq("Sonatype Releases" at "https://oss.sonatype.org/content/repositories/releases/")
set scalaVersion := "2.10.3"
console
```

And let's play with Breeze!

<<TODO>>

## Quickstart

Ready for more? See our [[quickstart]] and [this introduction](http://darrenjw.wordpress.com/2013/12/30/brief-introduction-to-scala-and-breeze-for-statistical-computing/)!

## Contributors

(c) David Hall, 2009 -

Portions (c) Daniel Ramage, 2009 - 2011

* Jason Zaugg (@retronym)
* Alexander Lehmann (@afwlehmann)
* Jonathan Merritt (@lancelet)
* Keith Stevens (@fozziethebeat)
* Jason Baldridge (@jasonbaldridge)
* Timothy Hunter (@tjhunter)
* Dave DeCaprio (@DaveDeCaprio)
* Daniel Duckworth (@duckworthd)
* Eric Christiansen (@emchristiansen)
* Marc Millstone (@splittingfield)
* Mérő László (@laci37)
* Alexey Noskov (@alno)
* Devon Bryant (@devonbryant)
* Kentaroh Takagaki (@ktakagaki)
* Sam Halliday (@fommil)
* Chris Stucchio (@stucchio)
* Xiangrui Meng (@mengxr)

and others (contact [David Hall](https://github.com/dlwh) if you've contributed code and aren't listed).