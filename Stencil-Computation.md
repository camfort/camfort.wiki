# Verifying stencil computations

A stencil computation is assignment to individual elements of an array
iteratively by an expression that involves arrays indexed by some function of
the indices used to assign to the target.

A simple example in Fortran to such computations is Laplace transformation as
given below:

```fortran
do i = 1, (n-1)
  b(i) = a(i-1) - 2*a(i) + a(i+1)
end do
```

Here as the induction variable `i` determines values of array `b` according to
linear cobination of elements of `a` and in particular the indices are a
function of the induction variable.

We provide a way to describe the shapes of the access patterns, infer, and
automatically verify them using CamFort when the induction variables are
_neighbouring indices_. This means if the induction variable on the LHS
is `i`, then the all accesses using that index on the RHS have to be in the form
of `i + k`, where `k` is some constant.

For all the examples below, assume that assignments occur in a `DO` loop and
the induction variable of the loop is the indexing variable on the LHS of the
assignment.

## Syntax

There are two main annotations. One is to describe the shape of a stencil
computation and the other for aliasing complicated regions to familiar names
for formatting comprehension purposes.

All the specifications are embedded in comments. For all the examples below
Fortran 90 style `!` is used to indicate comments. Please change it according
to the version of Fortran you are using.

An importing part of syntax to remember is that `=` must always be the first
character of the comment if it is an annotation, this makes CamFort's life
easier and provides a visual clue to the programmer as to what is an annotation
and what is not.

### Stencil specifications

Stencil specifications annotate assignments that fit our stencil definition
above and use neighbouring indices on the RHS. These annotations have the
following general form:

```
!= stencil [<approx>,] [readOnce,] <region> :: <variable>
```

Here `<region>` is the main description of the access pattern. How regions are
constructed is explained later.

The term `<approx>` is used for approximations. They are also explained later.

Since RHS of the stencil computation might have multiple arrays being accessed,
the specification needs to be associated with `<variable>` which is a case
insensitive token representing an identifier.

Consider the following example:

```fortran
!= stencil centered(depth=1, dim=1) :: a
!= stencil reflexive(dim=1) :: b
x(i) = a(i-1) + a(i) + a(i+1) + b(i)
```

Don't worry about the regions themselves for this example. The important thing
is as you can see that the induction variable `i` is used for two different
namely `a` and `b` and are different access patterns. So, separate
annotations are needed to check consistency.

The last part of the syntax is the optional `readOnce` modifier that specifies
uniqueness of the access pattern per array. For example a specification for
for array `a` that involves the subexpression `a(i+1) + a(i+1)` can never be
`readOnce` because `i+1` is repeated while indexing `a`.

Note that there can be no Fortran statement between a stencil specification
and stencil computation. It is possible for computation to be broken into
multiple statements in that case the specification must be attached to the
assignment we array access on the LHS with the induction variable(s). Example:

```fortran
x = a(i) + a(i+1)

!= stencil forward(depth=1, dim=1) :: a
b(i) = x
```

The following example on the other hand is not valid:

```fortran
!= stencil forward(depth=1, dim=1) :: a
x = a(i) + a(i+1)
b(i) = x
```

### Aliasing

Aliases are the second form of annotations for stencil verification. They are
for convenience, code reuse, and increasing specification comprehension. They
allow giving names to base or derived regions.

The general syntax is as follows:

```
!= stencil <alias> = <region>
```

The `<region>` is described later and `<alias>` is a case insensitive
identifier. Wherever a base region can be used in the syntax an alias can also
be used.

Example usage is shown below:

```fortran
!= stencil fivepoint = centered(depth=1,dim=1)*reflexive(dim=2) + centered(depth=1,dim=2)*reflexive(dim=1)

call f(42)

!= stencil fivepoint :: a
b(i,j) = a(i,j) + a(i+1,j) + a(i-1,j) &
       + a(i,j-1) + a(i,j+1)
```

As demonstrated above the alias declaration can appear independently so long as
it is in the some program unit.

### Regions

The region are the building blocks of stencil specifications. They describe the
area around the induction variable that can be used to access an array. There
are four different kinds of regions. Their descriptions are given below.

Centered region is explored in depth, while more brief descriptions are given
for the others as they are similar.

#### Centered

Centered regions have the following general syntax:

```
centered(depth=k, dim=d[, irreflexive])
````

Depth, `k`, is a positive integer that describes the extent of offsets from the
induction variable that gets accessed. In centered regions, this `k` extends
to both sides of the induction variable.

Here's an example centered annotation and a conforming stencil computation.

```fortran
!= stencil centered(depth=2, dim=1) :: b
a(i) = b(i-2) + b(i-1) + b(i) + b(i+1) + b(i+2)
```

The following, however, fails to conform because not every index up to `2`,
namely `i-1`, appears as an access to `b`.

```fortran
!= stencil centered(depth=2, dim=1) :: b
a(i) = b(i-2) + b(i) + b(i+1) + b(i+2)
```

Dimension comes into effect when there are multiple induction variables
accessing an array. For example if the induction variable appeared in the
second dimension of a three dimensional array it would be specified as
follows:

```fortran
!= stencil centered(depth=2, dim=2) :: b
a(i) = b(0,i-2,0) + b(42,i-1,24) + b(0,i,0) + b(0,i+1,0) + b(1,i+2,1)
```

It is possible to talk about multiple regions simultaneously, but this will
be covered later while discussing operators.

Finally the optional `irreflexive` modifier allows region's origin to be
excluded from the required pattern. This is observed to be a common pattern
in naturally occurring access patterns.

Here's an example:

```fortran
!= stencil centered(depth=2, dim=1, irreflexive) :: b
a(i) = b(i-2) + b(i-1) + b(i+1) + b(i+2)
```

As you can see, the array access `b(i)` is missing, but the specification with
a centered region still conforms due to `irreflexive` modifier.

#### Forward

Forward regions have the following general syntax:

```
forward(depth=k, dim=d[, irreflexive])
```

Forward region is like centered except the indices range from the induction
variable `i` to `i+k` for some depth `k`.

Here's a conforming example:

```fortran
!= stencil forward(depth=3, dim=1) :: b
a(i) = b(i) + b(i+1) + b(i+2) + b(i+3)
```

#### Backward

Backward regions have the following general syntax:

```
backward(depth=k, dim=d[, irreflexive])
```

Backward region is like centered except the indices range from the induction
variable `i` to `i-k` for some depth `k`.

Here's a conforming example:

```fortran
!= stencil backward(depth=3, dim=1) :: b
a(i) = b(i) + b(i-1) + b(i-2) + b(i-3)
```

#### Reflexive

Reflexive regions have the following general syntax:

```
reflexive(dim=d)
```

Note that reflexive modifiers do not take depth parameter or irreflexive
modifier like the rest of the base regions.

Reflexive regions specify that a conforming array is only accessed at the
induction variable.

Here's a conforming example:

```fortran
!= stencil reflexive(dim=1) :: b
a(i) = b(i)
```

This seems pretty useless, but it greatly increases specificity of
specifications when used with operators.

### Operators

Operators are used to combine base regions or aliased regions together to
produce other regions. Operators are the essential mechanism for expressing
tight specifications on custom access patterns.

#### Addition

Addition, `+`, expresses disjunction of regions meaning that if all of the
individual indices conform with either side of `+`, then the whole stencil
computation conforms.

Here's an example:

```fortran
!= stencil forward(depth=1,dim=1,irreflexive) + backward(depth=2,dim=1,irreflexive) :: b
a(i) = b(i-2) + b(i+1)
```

This conforms because `i-2` is drawn from indices of the `backward` pattern
while `i+1` is drawn from `i+1`.

Operands of `+` are independent and in the example above they represent disjoint
regions, but it is possible to overlay them without changing the meaning.

One thing to note here is that if `backward(depth=2, dim=1, irreflexive)` was
the whole region without `+` operator, then both `i-1` and `i-2` had to appear
within the access patterns, but combining it with `+` operator changes the
meaning of the specification. So the access patterns no longer **must** be drawn
from the whole region, but **may** be drawn from the region.

#### Product

As addition represents disjunction, product, `*`, represents conjunction. It is
used to specify what happens on different dimensions of the same array.

Consider the following specification:

```
!= stencil forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
```

Assuming `b` is two dimensional and `i` and `j` are used to index its
dimensions respectively, the first dimension is drawn from `i` and `i+1`,
while the second dimension is drawn from `j` and `j-1`. Now the important
bit is for a stencil computation to conform with this specification, all
combinations of these must be present.

Here is a stencil computation that conforms with the specification above:

```fortran
a(i,j) = b(i,j) + b(i+1,j) + b(i,j-1) + b(i+1,j-1)
```

Here is one that does not:

```fortran
a(i,j) = b(i,j) + b(i+1,j-1)
```

### Approximations

Approximations are a way of removing strictness of regions. Consider the final
example above. Although the stencil did not conform with the specification,
the region described in the specification covers the access patterns of the
stencil. We can express this notion of upper bound using `atMost` approximation.

Here is how the last example can be made to conform:

```fortran
!= stencil atMost, forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
a(i,j) = a(i,j) + a(i+1,j-1)
```

Similarly, for overly complicated stencils, it might be easier to specify a
a lower bound rather than an exact specification. For lower bounds, `atLeast`
approximation is used.

For example consider the following specification:

```fortran
!= stencil atLeast, forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
```

Any pattern that contains `a(i,j) = b(i,j) + b(i+1,j) + b(i,j-1) + b(i+1,j-1)`
would conform with this specification.

Here is a conforming example:

```fortran
a(i,j) = b(i,j) + b(i+1,j) + b(i,j-1) + b(i+1,j-1) + b(i,j+1) + b(i+1,j+1)
```

Astute reader will realise that there is another region that express this
pattern without needing for approximations, hence leaving less room for
error in stencil computation, namely
`forward(depth=1,dim=1) * centered(depth=1,dim=2)`.

Indeed, for nearly all stencil computations the shape can be expressed without
approximations, but in some cases approximations may vastly simplify the region.

## Usage

Stencil verification is done via `camfort` command line tool. There are three
main functions namely, checking, inference, and synthesis. Below lies their
descriptions and usage information.

### Checking

Checking is the essential mechanism for verification. It takes your project or
source file and checks the annotations with respect to the stencil computations.
It does not complain if there are stencils in the code that are not annotated.

As long as you are willing to write annotations manually, this is the only tool
command you will need.

The command syntax is:

```
$ camfort stencil-check <src file/dir>
```

Here's a succeeding example:

```
$ cat stencil-example.f90
program stencil_example
  integer, dimension(10) :: a, b
  integer :: i

  do i = 2, 9
    != stencil readOnce, centered(depth=1, dim=1, irreflexive) :: b
    a(i) = b(i-1) * 2 * b(i+1)**3
  end do
end program stencil_example

$ camfort stencils-check stencil-example.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Checking stencil specs for "stencil-example.f90"

Output of the analysis:

stencil-example.f90
(7:5,7:33)	Correct.
```

Here's an inconsistent example:

```
$ cat stencil-example.f90
program stencil_example
  integer, dimension(10) :: a, b
  integer :: i

  do i = 2, 9
    != stencil readOnce, centered(depth=1, dim=1) :: b
    a(i) = b(i-1) * 2 * b(i+1)**3
  end do
end program stencil_example

$ camfort stencils-check stencil-example.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Checking stencil specs for "stencil-example.f90"

Output of the analysis:

stencil-example.f90
(7:5,7:33)	Not well specified:
		  expecting: stencil readOnce, (centered(depth=1, dim=1)) :: b
		  inferred:  stencil readOnce, (centered(depth=1, dim=1, irreflexive)) :: b
```

### Inference

Inference is a mechanism to help you integrate annotations into a project and
help you figure out what complicated specifications should be.

Given the source code, this command computes the specifications for all valid
stencil computations and report back to the command line.

The command syntax is:

```
$ camfort stencils-infer <src file/dir>
```

Example usage:

```
$ cat stencil-example.f90
program stencil_example
  integer, dimension(10) :: a, b
  integer :: i

  do i = 2, 9
    != stencil readOnce, centered(depth=1, dim=1) :: b
    a(i) = b(i-1) * 2 * b(i+1)**3
  end do
end program stencil_example

$ camfort stencils-check stencil-example.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Infering stencil specs for "stencil-example.f90"

Output of the analysis:

stencil-example.f90
((6,5),(6,33)) 	stencil readOnce, (centered(depth=1, dim=1, irreflexive)) :: b
```

### Synthesis

Synthesis takes inference a step further and places appropriate annotations in
the source code after inference automatically. We suggest you first do inference
and see if you are convinced by the specifications and then use synthesis to
insert them back into your source code.

The command syntax is:

```
$ camfort stencils-synth <src file/dir> <dst file/dir>
```

Example usage:

```
$ camfort stencils-synth stencil-example.f90 dst/stencil-example.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Synthesising stencil specs for "stencil-example.f90"


Writing refactored file to: dst/stencil-example.f90
Writing dst/stencil-example.f90
```
