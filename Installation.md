## Fast installation

If you want to only feel Breeze and give it a chance and you don't want to bother with installation, run `sbt`, configure a new project and run interactive console:

```scala
$ sbt
set scalaVersion := "2.10.3" // or 2.11.3
set libraryDependencies += "org.scalanlp" %% "breeze" % "0.10"
set libraryDependencies += "org.scalanlp" %% "breeze-viz" % "0.11.2"
set resolvers += "Sonatype Releases" at "https://oss.sonatype.org/content/repositories/releases/"
console
```

That's all! Now, you can go to [[Quickstart]] or read the instruction for recommended installation way:

## Recommended installation

We assume, that you have installed `SBT` 0.13.x or later. Add these lines to your SBT project definition:

```scala
libraryDependencies  ++= Seq(
            // other dependencies here
            "org.scalanlp" %% "breeze" % "0.10",
            // native libraries are not included by default. add this if you want them (as of 0.7)
            // native libraries greatly improve performance, but increase jar sizes.
            "org.scalanlp" %% "breeze-natives" % "0.10"
)

resolvers ++= Seq(
            // other resolvers here
            "Sonatype Releases" at "https://oss.sonatype.org/content/repositories/releases/"
)

// Scala 2.9.2 is still supported for 0.2.1, but is dropped afterwards.
scalaVersion := "2.11.1" // or 2.10.3 or later
```

Then run `sbt update` so SBT will download them from maven central.

### Get the trunk version

If you want to use `0.11-SNAPHOST` version instead of the latest release, which is `0.10`, add to `libraryDependencies`:

```scala
"org.scalanlp" %% "breeze" % "0.11-SNAPSHOT"
```

and insert into `resolvers`:

```scala
"Sonatype Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots/"
```

## Maven

Maven looks like this:

```xml
<dependency>
  <groupId>org.scalanlp</groupId>
	<artifactId>breeze_2.10</artifactId>
	<version>0.10</version>
</dependency>
```

## Other build tools

http://mvnrepository.com/artifact/org.scalanlp/breeze_2.11/0.10 (as an example) is a great resource for finding other configuration examples for other build tools.

## Building Breeze

You should not need to build Breeze yourself but in the case you do, here are the steps:

Breeze is [hosted on github](https://github.com/scalanlp/breeze) and is built with [sbt](https://github.com/sbt/sbt/).

Set up `sbt` following their instructions, and then run `sbt`. The following targets are useful:

*  `compile`        -- Builds the library
*  `test`           -- Runs the unit tests
*  `doc`            -- Builds scaladoc for the public API
*  `publish-local`  -- Copies jars to local Ivy repository.
*  `assembly`       -- Builds a distributable jar
*  `console`        -- starts a scala repl

**Note:** you might need more than the default amount of memory to get Breeze to build. The following environment variable is known to work well:

```bash
export SBT_OPTS="-Xmx3g -XX:+CMSClassUnloadingEnabled -XX:PermSize=256M -XX:MaxPermSize=512M"
```