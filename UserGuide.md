This guide aims to be a little more in-depth than the [[QuickStart]], which is more of a tour of the high level features of Breeze. There is also the [[Breeze Linear Algebra]] guide, which functions as a cheat sheet, especially for Matlab and Numpy users. Much of this guide is patterned after the [NumPy User Guide](http://docs.scipy.org/doc/numpy/user/). API documentation is available at http://www.scalanlp.org/api.

# Introduction

## What is Breeze?

The goal of Breeze is to be the scientific computing platform for Scala. It is patterned after NumPy, Matlab, and R, to varying degrees, but tries to make sure everything is "Scalaic". At the moment, Breeze provides dense linear algebra, numerical routines, optimization, random number generation, and more.

# Breeze Basics

At the core of Breeze is the [[Tensor]] hierarchy, which includes [[DenseVector]], [[DenseMatrix]], [[SparseVector]], [[HashVector]], [[CSCMatrix]], [[Counter]], and [[Counter2]]. These data structures are designed to be efficient, using existing native libraries for operations where possible (based on the [jblas library](http://jblas.org/)), and code generated loops where not. 

## Creating Vectors and Matrices


## DenseVectors

Main page: [[DenseVector]]

breeze.linalg.DenseVector is the simplest Tensor type in Breeze; it's basically a glorified wrapper around an Array that supports numeric operations via the [[NumericOps]] interface. (See the Operators section for more information.)
XXX


## Operators

All math-y types (mostly Tensors at this point) in Breeze derive from [[NumericOps]], which provide handy operator methods for basic operations.

## Universal Functions: UFuncs and URFuncs

## 