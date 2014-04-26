Breeze is a generic, clean and powerful **[Scala](http://www.scala-lang.org/) numerical processing library** patterned after [NumPy](http://www.numpy.org/), [Matlab](http://en.wikipedia.org/wiki/MATLAB) and [R](http://www.r-project.org/) and licensed under [Apache Public License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html) Breeze, previously known as **Scalala**, provides dense linear algebra, numerical routines, optimization, random number generators and signal processing among others. The latest release is **0.7** and the current version is 0.8-SNAPSHOT. The minimum Scala version is 2.10.3. 

Breeze is a part of [[ScalaNLP project]], a scientific computing platform for [Scala](http://www.scala-lang.org/). Other modules are [Breeze-viz](https://github.com/scalanlp/breeze-viz) (visualization library), [Nak](https://github.com/scalanlp/nak) (machine learning) and [Chalk](https://github.com/scalanlp/chalk) (natural language processing).

Discuss and get help on our [mailing list](https://groups.google.com/forum/#!forum/scala-breeze) or StackOverflow questions using [scala-breeze](http://stackoverflow.com/questions/tagged/scala-breeze) tag. See our [documentation](https://github.com/scalanlp/breeze/wiki/_pages). [[Want to contribute?|Contribution]]

## Using Breeze
### SBT (0.10.x or later)

For **SBT**, add these lines to your SBT project definition:
```scala
libraryDependencies  ++= Seq(
            // other dependencies here
            "org.scalanlp" % "breeze_2.10" % "0.7",
            // native libraries are not included by default. add this if you want them (as of 0.7)
            // native libraries greatly improve performance, but increase jar sizes.
            "org.scalanlp" % "breeze-natives_2.10" % "0.7",
)

resolvers ++= Seq(
            // other resolvers here
            // if you want to use snapshot builds (currently 0.8-SNAPSHOT), use this.
            "Sonatype Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots/",
            "Sonatype Releases" at "https://oss.sonatype.org/content/repositories/releases/"
)

// Scala 2.9.2 is still supported for 0.2.1, but is dropped afterwards.
// Don't use an earlier version of 2.10, you will probably get weird compiler crashes.
scalaVersion := "2.10.3"
```

### Maven

Maven looks like this:

```xml
<dependency>
  <groupId>org.scalanlp</groupId>
	<artifactId>breeze_2.10</artifactId>
	<version>0.6.1</version>
</dependency>
```

### Other build tools

http://mvnrepository.com/artifact/org.scalanlp/breeze-math_2.10/0.6.1 (as an example) is a great resource for finding other configuration examples for other build tools.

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