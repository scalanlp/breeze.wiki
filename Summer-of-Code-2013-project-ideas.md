Breeze is applying to participate in Google's Summer of Code this year. This is our invitation for students with strong backgrounds / interests in statistics, planning, and natural language processing to participate. We're structuring participation as a combination of a few smaller preliminary tasks and a choice of a more substantial task with both a strong research flavor and applicability to hard problems of significant economic importance.

First, the simpler projects, mostly involving porting existing code into Breeze in an idiomatic way. [Spire's](https://github.com/non/spire) numerical tower for Scala will be good background for these tasks. Listed in order of increasing complexity: 
- Currently, [log-domain arithmetic](https://en.wikipedia.org/wiki/Logarithmic_number_system) is used at key points in an ad-hoc way to preserve sufficient precision when working with very small probabilities. You would implement a log-domain number type and adapt the ad-hoc uses of log-domain arithmetic in the library to use it.
- Do the same with [compensated floating-point arithmetic](https://en.wikipedia.org/wiki/Compensated_summation).
- Fix [Edward Kmett's implementation of automatic differentiation in Scala](https://github.com/ekmett/scala-ad), referring to his Haskell implementation of same, and integrate it into Breeze in a way that composes well with Breeze's existing functionality.
- Add support for [Lévy alpha-stable random variables](https://en.wikipedia.org/wiki/Stable_distribution) to Breeze. [This matlab code](http://math.bu.edu/people/mveillet/html/alphastablepub.html) is available to be adapted.
- Implement the [Dempster-Shafer Theory / Transferable belief model representation of uncertainty](https://en.wikipedia.org/wiki/Transferable_belief_model), based on [Smets' matlab code](http://iridia.ulb.ac.be/~psmets/#G), but in a way idiomatic to Breeze. See also [improvements to the model by Chuanhai Liu](http://www.stat.purdue.edu/~chuanhai/).
- Implement the improvements from Streams in Linear Algebra [here](http://okmij.org/ftp/Streams.html#LA).
- Improve the plotting library, possibly redesigning the API along the lines of ggplot2.
- Implement a GPU-based linear algebra layer for Breeze based on JavaCL.
- Unify the machine learning classification package, using R's formula syntax as the basis for the API.

The following are the more substantial projects. Several are about using Breeze with the foregoing improvements to add capabilities and perform planning experiments with the [Figaro](https://www.cra.com/commercial-solutions/probabilistic-modeling-services.asp) language for probabilistic programming:
- Implement a shrinkage scheme for Figaro's particle filter to reduce its variance and make it more useful for larger problems.
- Implement more general notions of sequence utility to guide sampling / planning. C.f. [Pareto frontier](https://en.wikipedia.org/wiki/Pareto_frontier) and [stochastic dominance](https://en.wikipedia.org/wiki/Stochastic_dominance).
- Parallelize inference in Figaro.
- Incorporate inference ideas from research on planning in POMDPs, combinatorial optimization, importance sampling, rare-event sampling, and recent developments in classical planning, trying to bias search / sampling in generally useful ways but not biasing estimates or compromising completeness. Anytime planning / estimation strongly preferred. See Hall's [skyplan](https://github.com/dlwh/skyplan) for inspiration.

You should select what you think will be a summer's worth of these, with a few from the simple list and one from the substantial list, expand on the substantial ideas with your own, and be prepared to discuss the details. You are also welcome to come up with your own project, so long as it fits with Breeze's mission.

Contact difranco or dlwh on github if you're interested and we'll discuss further.