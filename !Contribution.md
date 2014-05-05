We need your help! Here's how you can contribute:
  * Take a look at the [Issues page](https://github.com/scalanlp/breeze/issues), especially those with the #helpwanted tag. Implement any of these.
  * File bugs or feature requests. Asking questions on the mailing list is great too. If you're confused by something, it means we need to add a new feature or document an existing one better.
  * Look at the [Matlab function reference](http://www.mathworks.com/help/matlab/functionlist.html) and implement functions that seem to be missing. (Unit tests, please!)
  * Help improve the [[UserGuide]] or anything else on the wiki.
  * Contribute examples that use Breeze to the [Breeze Examples repository](https://github.com/dlwh/breeze-examples)
  * Tackle a bigger project! Want to make a GPU vector library? Want to rework the visualization component? We'd love to have you join us!

## Project ideas (Google Summer of Code)

Students with strong backgrounds / interests in statistics and natural language processing are encouraged to submit improvements to breeze. This list will form the basis of our participation in the next Google Summer of Code, so taking on a few of these in the meantime is an excellent way to prepare to participate.

- Currently, [log-domain arithmetic](https://en.wikipedia.org/wiki/Logarithmic_number_system) is used at key points in an ad-hoc way to preserve sufficient precision when working with very small probabilities. You would implement a log-domain number type and adapt the ad-hoc uses of log-domain arithmetic in the library to use it.
- Do the same with [compensated floating-point arithmetic](https://en.wikipedia.org/wiki/Compensated_summation).
- Fix [Edward Kmett's implementation of automatic differentiation in Scala](https://github.com/ekmett/scala-ad), referring to his Haskell implementation of same, and integrate it into Breeze in a way that composes well with Breeze's existing functionality.
- Add support for [Lévy alpha-stable random variables](https://en.wikipedia.org/wiki/Stable_distribution) to Breeze. [This matlab code](http://math.bu.edu/people/mveillet/html/alphastablepub.html) is available to be adapted.
- Implement the [Dempster-Shafer Theory / Transferable belief model representation of uncertainty](https://en.wikipedia.org/wiki/Transferable_belief_model), based on [Smets' matlab code](http://iridia.ulb.ac.be/~psmets/#G), but in a way idiomatic to Breeze. See also [improvements to the model by Chuanhai Liu](http://www.stat.purdue.edu/~chuanhai/).
- Implement the improvements from Streams in Linear Algebra [here](http://okmij.org/ftp/Streams.html#LA).
- Improve the plotting library, possibly redesigning the API along the lines of ggplot2.
- Implement a GPU-based linear algebra layer for Breeze based on JavaCL.
- Unify the machine learning classification package, using R's formula syntax as the basis for the API.

You are also welcome to come up with your own project, so long as it fits with Breeze's mission.

Contact difranco or dlwh on github if you're interested and we'll discuss further.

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

## expand macro

expand is a macro annotation that is used for code generation in Breeze.

The basic idea behind @expand is you start with something like:

```scala
implicit val foo: Impl[Double, Double]  = ???
```

and then you replace it with

```scala
@expand
implicit def foo[@expand.args(Int, Double, Float, Long) T]: Impl[T, T]  = ???
```

which generates code equivalent to:

```scala
implicit def foo_Int: Impl[Int, Int] = ???
implicit def foo_Float: Impl[Float, Float] = ???
implicit def foo_Long: Impl[Long, Long] = ???
implicit def foo_Double: Impl[Double, Double] = ???
```

If you have more than one type parameter with `expand.args`, the full cross product gets generated.

There are three remaining pieces to `expand`: @exand.valify, @expand.sequence, and @expand.exclude. `expand.valify` just replaces the def with a val, which you can only do if there are no type or value arguments left after expansion. `sequence` is for associating values with expanded type parameters, and `exclude` is for omitting particular configurations from the cross product. For example:

```scala
@expand
@expand.exclude(Double, Double)
implicit def foo[@expand.args(Int, Double) T, 
                        @expand.args(Int, Double) U]
                       (implicit @expand.sequence[T](0, 0.0) zero: T): Impl[T, U]  = zero
```

will generate 

```scala
implicit def foo_Int_Int: Impl[Int, Int] = 0
implicit def foo_Int_Double: Impl[Int, Double] = 0
implicit def foo_Double_Int: Impl[Double, Int] = 0.0
```

The Double,Double version is `exclude`d, so it doesn't get generated.

`sequence` sees that you want to associate `zero`'s value with `T`, and so `zero` is replaced with 0 if T is Int and 0.0 if T is Double. Note that it is the *ordering* that matters. If I had written `@expand.sequence[T](0.0, 0) zero`, then `zero` would be 0.0 if T is Int, and 0 if T is Double. 

One last trick is that if a `sequence`d value is used as a function, then the corresponding function is inlined. So... 

```scala
@expand
def bar[@expand.args(Int) T](@expand.sequence[T]({_ + _}) op: (T,T)=>T) = {
   op(3,4)
}
```

is

```scala
def bar_Int = 3 + 4
```

I should note that the declared type of an `@sequenced` parameter does not matter at all. I could have declared `op`'s type to be BLAH, and everything would have worked fine. I usually declare it to be something reasonable in code (like in the examples), as a kind of skeuomorphism. 

### expand and @specialized

As for the relationship between @expand and @specialized: They overlap but they both can coexist. @expand tries to do much less than @specialized, which is to say, expand doesn't try to make the specialized classes inherit from the non-specialized; it just does name mangling and code generation. It also (currently) only works on defs. I'll probably extend it to classes at some point.

### @expand-ing arity

Another future direction for expand or an expand-like macro is to make it generate classes and methods for variable arity's (e.g. things like TupleN)
