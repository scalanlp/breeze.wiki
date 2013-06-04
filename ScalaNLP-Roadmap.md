# Purpose and Introduction

The purpose of this document is to (loosely!) plot out the direction of ScalaNLP over the next months and years.

Jason Baldridge (@jasonbaldridge), Dan Garrette (@dhgarrette), and David Hall (@dlwh) sat down over Skype recently to talk. We were mostly talking about the direction of the ScalaNLP project, taken as a whole, and what we want it to be. Among other things, we decided that clandestine Skype meetings should be avoided in favor of a mailing list. 

Said mailing is here: https://groups.google.com/group/scalanlp-discuss.  Please join it if you are interesting in talking about the direction of the overall ScalaNLP project, or the organization of any of its libraries.

**Contributors** We're also very interested in getting more contributors! We're happy to talk about projects, things you'd like to do, whatever. If you do Scientific Computing, ML, or NLP, we would like to have you! Thanks to everyone who's contributed code and documentation so far! 

# Current Status

There are currently 4(?) projects associated with the ScalaNLP ecosystem:

1. [Breeze](https://github.com/scalanlp/breeze): Linear algebra, numerics, machine learning, text processing, visualization
1. [Nak](https://github.com/scalanlp/nak): Machine Learning
1. [Chalk](https://github.com/scalanlp/nak): Text Processing
1. [Epic](https://github.com/dlwh/epic): Parsing and Structured Prediction

So, obviously there's some overlap. Breeze is currently probably the best known of these libraries, but the others have a lot of good stuff in them. Nak and Chalk are both based on the moribund and outdated (but still useful!) Apache OpenNLP libraries, which Jason was one of the original creators of. Epic is still kind of research code (by David), but it's slowly being made more generally useful.

What we have, then, is basically two or three projects being merged into one, and so naturally there is some overlap. In addition, Breeze is pretty old as Scala libraries go--pieces of it really date to 2008--and so it has a lot of functionality that is now done better in other Scala libraries. Also a lot of cruft. Inasmuch as Nak and Chalk are forks of OpenNLP, they suffer from similar problems.

# Basic directions

The basic ideas center around streamlining and Scalaifying all of the libraries, including removing duplication and cruft. The proposed high level organization is something like:

1. Breeze: Linear Algebra, Numerics, and Optimization. Basically Scipy/Numpy.
1. Nak: Machine learning, including pieces of Breeze-Learn as useful.
1. Chalk: Text Processing and "real" NLP,  including pieces of Breeze-Process as useful.
1. Unnamed vizualization library: Spin out the breeze-viz component. Hopefully find someone else who really likes visualization to take care of it.
1. Epic: Epic stays as it is.

The dependency structure would look something like Breeze -> {Everything Else}, Nak -> Chalk, Epic -> Chalk (maybe).

More project-specific notes follow. 

## Breeze

Breeze needs to slim down. Almost everyone who uses Breeze just uses the linear algebra, and maybe the sampling and optimization components of breeze-learn. 

Progress: Breeze Process is now integrated into Chalk. Optimization and sampling are now in Breeze Math. The rest of Breeze Learn still needs to be dealt with.

### Breeze and Not-Invented-Here Syndrome
 David is a recovering NIH sufferer. To help him in his recovery, Breeze needs to offload functionality to other libraries. We've made some progress recently, including logging, in particular. But we still need to remove a few other layers, including serialization and configuration, from the bottom of the stack. We're also leaning towards removing large chunks from the "top" of the stack, including the entire breeze-process component.

Progress: This is much improved, if I may say so myself. Configuration and Serialization still need to be dealt with.

### Breeze and Spire

Subcase of the above. Spire provides a great basis for the algebra components of Breeze, modulo mutability and a few choices of operator names. The biggest concern here is to not raise the abstraction level in Breeze any higher than it already is.

Progress: None.

### Breeze and Visualization

David has never really wanted to maintain a visualization library: it's not his focus, and he doesn't really even use it. He's happy to leave what's there and fix bugs, but he feels that someone else would be better suited to maintaining and expanding it. 

One thing that seems clear is that there's a lot of awesome stuff going on in the info-visualization community right now (e.g. d3.js), and we're more or less making matlab-esque plots. That's fine as it is, but it shouldn't be the premiere data visualization library for Scala. (Right now it might be the only one?!?) Processing and Prefuse both look like good JVM-based options to wrap. Maybe we just output d3 and open a browser window? (ugh.)

Progress: None.

## Nak

Nak mostly needs to modernize and scala-ify. Jason is currently gutting the old classifiers in favor of liblinear, with some Scala friendly wrapping around it and code to help with indexing features under the hood. Some pieces from Breeze will potentially be useful. 

## Chalk

As with Nak: Modernization and Scala-ification. There is a lot that can be done to simplify and streamline the code base and make it more capable and general at the same time.

Jason in particular is interested in the issue of representing datasets and annotation, and in particular, UIMA integration (including whether to even worry about it at all). UIMA gets the basic CAS idea right (essentially, a map representing standoff markup) but its implementation overwrought in the extreme. It pretty much casts NLP components as actors (e.g. compare initialize, process, shutdown from UIMA with Akka's preStart, receive, and postStop), but it uses mutable data-structures and seems to leave plenty of room open for errors (errors created by programs that happily compile). Also, UIMA is very tooling heavy, and relies a great deal on Eclipse to get analysis engines defined and in use. It really seems like there could be nice evolution of the core ideas in UIMA to an Akka-based setup that more flexibly hooks into other tooling (and have that tooling be more modern, e.g. based on Play, etc, rather than Java Swing).

## Some other general questions and observations

1. What is our relationship to large-scale libraries like Spark and OptiML? Should we be playing the large-scale game?
1. What about Factorie?
1. As we start offloading more functionality, we need to start worrying about dependency weight. We should identify good libraries and try to stick to them as much as possible without letting the dependency graph get out of control. See here for proposals: [[ScalaNLP-Dependencies]].

# Breeze specific short term roadmap

## v0.4

### Math:
* Flesh out Matrices
    * Comprehensive Matrix Tests using ScalaCheck
    * Registries for Matrix
    * Finish CSCMatrix, including operators and slicing
* Optimization and testing
    * Verification that registries for operators are fully functional, and all implementations are loaded into them.
    * Add various benchmarks to ensure nothing is horribly slow
* Numpy-style broadcast operations


### Learn:
* unified classification architecture based on loss functions, along the lines of R's glm model specs.
* Merge into Nak

### Nak
* Rework the API to use breeze.data classes and making training and use of models more straightforward. (Already well underway.)
* Get rid of the old opennlp maxent code after ensuring that the liblinear replacements maintain or improve on the core NLP functionality in Chalk.

### Chalk
* Simplify the tools, e.g. get rid of all deprecated classes and use Scala companion objects (w/ default args) in place of Java factories with 5-10 versions of the same method but different argument lists.
* Use Nak's liblinear solvers rather than the legacy opennlp maxent ones.
* Make it really easy to use the MASC corpus annotations to create models such that anyone can build their own. (Basically: ensure that all models that might be distributed to work with Chalk are able to be built from scratch using a simple set of instructions and access to the data.)