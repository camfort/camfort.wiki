# Verifying stencil computations

A stencil computation consists of an iteratated assignment to elements of an array by an expression that involves arrays indexed by some function of the indices used to assign to the target.

Stencil computations are common in numerical code and hence in scientific computing.

A simple example in Fortran as such computations is the Laplace transform:

```fortran
do i = 1, (n-1)
  b(i) = a(i-1) - 2*a(i) + a(i+1)
end do
```

Here the induction variable `i` determines values of array `b` according to a linear combination of elements in `a`. The indices of `a` are functions of the induction variable `i`.

A stencil specification is a way describe this computation in a way that can be checked automatically.  You embed stencil specifications in your code as a formatted comment:

```fortran
do i = 1, (n-1)
  !=  stencil centered(depth=1, dim=1) :: a
  b(i) = a(i-1) - 2*a(i) + a(i+1)
end do
```

The benefit of stencil specifications is that they provide a high level description of the intention of the code. This is more concise, easier to read and less prone to errors than the implementation itself. You can then use CamFort to verify that the implementation matches the stencil.

We provide a way to describe the shapes of the access patterns, infer, and automatically verify them using CamFort when the induction variables are _neighbouring indices_. This means if the induction variable on the LHS
is `i`, then the all accesses using that index on the RHS have to be in the form of `i + k`, where `k` is some constant.

For all the examples below, assume that assignments occur in a `DO` loop and
the induction variable of the loop is the indexing variable on the LHS of the
assignment.

## Syntax

There are two main annotations. One is to describe the shape of a stencil
computation and the other for aliasing complicated regions to familiar names
for even better readability.

All the specifications are embedded in comments. For all the examples below
Fortran 90 style `!` is used to indicate comments. You should use whichever comment style is appropriate for the version of Fortran you are using.

An important part of syntax to remember is that `=` must always be the first
character of the comment if it is an annotation, this character is used to distinguish between these special annotation comments and normal human-readable comments. 

### Stencil specifications

Stencil specifications are used to annotate assignments within a loop. They have the
following general form:

```
!= stencil [<approx>,] [readOnce,] <region> :: <variable>
```

Here `<region>` is the main description of the access pattern. How regions are
constructed is explained later.

The term `<approx>` is used for approximations. They are also explained later.

Since the RHS of the stencil computation might have multiple arrays being accessed,
the specification needs to be associated with `<variable>` which is a case
insensitive token representing an identifier.

Consider the following example:

```fortran
!= stencil centered(depth=1, dim=1) :: a
!= stencil reflexive(dim=1) :: b
x(i) = a(i-1) + a(i) + a(i+1) + b(i)
```

Don't worry about the regions themselves for this example. The important thing
is as you can see that the induction variable `i` is used for two different arrays,
namely `a` and `b`, each with different access patterns. So, separate
annotations are needed to check consistency.

The last part of the syntax is the optional `readOnce` modifier that specifies
uniqueness of the access pattern per array. For example a specification for
for array `a` that involves the subexpression `a(i+1) + a(i+1)` can never be
`readOnce` because `i+1` is repeated while indexing `a`.

Note that the stencil specification must immediately preceed the stencil computation. If the computation is broken into multiple statements the specification must be attached to the
assignment into the target array. For example:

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

Aliases allow you to give names to base or derived regions. They are
for convenience, code reuse, and increasing readability. 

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

The alias declaration can appear anywhere in the program unit.

### Regions

The region are the building blocks of stencil specifications. They describe the
area around the induction variable that can be used to access an array. There
are four different kinds of regions. Their descriptions are given below.

We describe centered regions in depth and give more brief descriptions for the others as they are similar.

#### Centered

Centered regions have the following general syntax:

```
centered(depth=k, dim=d[, nonpointed])
````

Dim, `d` specifies the dimension that this region applies to corresponding to the dimensions of the array. We number dimensions from 1, so in the expression `a(x,y)`, `x` applies to dimension 1 and `y` applies to dimension 2.

Depth, `k`, is a positive integer that describes the extent of offsets from the
induction variable that are accessed. In centered regions, this `k` extends
to both sides of the induction variable.

Here's an example centered annotation and a conforming stencil computation.

```fortran
!= stencil centered(depth=2, dim=1) :: b
a(i) = b(i-2) + b(i-1) + b(i) + b(i+1) + b(i+2)
```

From this we can make the following observations:

1. The stencil specification correctly preceeds a stencil assignment
2. The specification declares that it is specifying how the array `b` is read
3. From the LHS of the assignment we see that the induction variable is `i`
4. From the specification we expect to see the first dimension of `b` accessed in a centered manner to depth 2. This means that we read from position `i`, `i-1` and `i+1` (depth 1) and `i-2` and  `i+2` (depth 2).
5. From the RHS of the assignment we can see that `b` is indeed accessed in this manner.

The following example, however, would fail to verify: 

```fortran
!= stencil centered(depth=2, dim=1) :: b
a(i) = b(i-2) + b(i+1) + b(i) + b(i+1) + b(i+2)
```

It fails because the assignment does not read from `b` in all the positions specified by the stencil. In particular we were expecting to read from `b(i-1)` but this is not present in the code.

The dimension comes into effect when there are multiple induction variables
accessing an array. For example if the induction variable appeared in the
second dimension of a three dimensional array it would be specified as
follows:

```fortran
!= stencil centered(depth=2, dim=2) :: b
a(i) = b(0,i-2,0) + b(42,i-1,24) + b(0,i,0) + b(0,i+1,0) + b(1,i+2,1)
```

It is possible to talk about multiple regions simultaneously, but this will
be covered later while discussing operators.

Finally the optional `nonpointed` modifier allows region's origin to be
excluded from the required pattern. We've seen this as a common pattern
in code.

Here's an example:

```fortran
!= stencil centered(depth=2, dim=1, nonpointed) :: b
a(i) = b(i-2) + b(i-1) + b(i+1) + b(i+2)
```

As you can see, the array access `b(i)` is missing, but the specification with
a centered region still conforms due to `nonpointed` modifier.

The term `nonpointed` is derived from the idea of a pointwise computation in which every input position maps directly onto the same output position. Each assignment in a pointwise computation is `pointed` and so a stencil ommiting that particular assignment is `nonpointed`.

#### Forward

Forward regions have the following general syntax:

```
forward(depth=k, dim=d[, irreflexive])
```

A forward region is like centered except the indices range from the induction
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

A backward region is like a centered region except the indices range from the induction
variable `i` to `i-k` for some depth `k`.

Here's a conforming example:

```fortran
!= stencil backward(depth=3, dim=1) :: b
a(i) = b(i) + b(i-1) + b(i-2) + b(i-3)
```

#### Pointed

Pointed regions have the following general syntax:

```
reflexive(dim=d)
```

Note that pointed regions do not take a `depth` parameter or a `nonpointed`
modifier like the rest of the base regions.

Pointed regions specify that a conforming array is only accessed at the
induction variable.

Here's a conforming example:

```fortran
!= stencil pointed(dim=1) :: b
a(i) = b(i)
```

This might seem pretty useless, as we will see in the next section it is useful when combining multiple regions together to build a more precise stencil.

### Operators

Operators are used to combine base regions or aliased regions together to
produce new regions. Operators are the essential mechanism for expressing
precise specifications on complex access patterns.

#### Addition

The addition operator, `+`, expresses disjunction (or-ing) of regions meaning that if every index conforms with etierh the left or the right side of `+`, then the whole stencil computation conforms.

Here's an example:

```fortran
!= stencil forward(depth=1,dim=1,nonpointed) + backward(depth=2,dim=1,nonpointed) :: b
a(i) = b(i-2) + b(i+1)
```

This conforms because the index `i-2` is drawn from indices of the `backward` pattern (on the right of the `+`) and the index `i+1` is drawn from the `forward` pattern (on the left of the `+`.

The operands of `+` are independent. In the example above they represent disjoint
regions because each index is drawn from one side only.  However, it is possible for the regions to overlap without changing the meaning.

One thing to note here is that if `backward(depth=2, dim=1, nonpointed)` was
the whole region without `+` operator, then both `i-1` and `i-2` have to appear
within the access patterns, but combining it with `+` operator changes the
meaning of the specification. So the access pattern no longer has to cover
 the whole region, but must lie within it.

#### Product

As addition represents disjunction, product, `*`, represents conjunction (and-ing). It is
used to specify what happens on different dimensions of the same array.

Consider the following specification:

```
!= stencil forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
```

Assuming `b` is two dimensional and `i` and `j` are used to index its
dimensions respectively, the first dimension is indexed at `i` and `i+1`,
while the second dimension is indexed at `j` and `j-1`. All combinations of these must be present.

Here is a stencil computation that conforms:

```fortran
!= stencil forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
a(i,j) = b(i,j) + b(i+1,j) + b(i,j-1) + b(i+1,j-1)
```

Here is one that does not:

```fortran
!= stencil forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
a(i,j) = b(i,j) + b(i+1,j-1)
```

This does not conform because we have not read from `(i,j-1)` or `(i+1,j)`.  A conformant stencil for this example would be:

```fortran
!= stencil diagonal = forward(depth=1,dim=1,nonpointed)*backward(depth=1,dim=2,nonpointed) 
!= stencil pointed(dim=1)*pointed(dim=2) + diagonal :: b
a(i,j) = b(i,j) + b(i+1,j-1)
```

Note that you cannot put a line break in a stencil but you can pull a subregion out as an alias.

### Approximations

Approximations are a way of removing strictness of regions. Consider the nonconforming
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
!= stencil atLeast, forward(depth=1,dim=1) * backward(depth=1,dim=2) :: b
a(i,j) = b(i,j) + b(i+1,j) + b(i,j-1) + b(i+1,j-1) + b(i,j+1) + b(i+1,j+1)
```

An astute reader will realise that there is another region that expresses this
pattern without needing for approximations, hence leaving less room for
error in stencil computation, namely
`forward(depth=1,dim=1) * centered(depth=1,dim=2)`.

Indeed, for nearly all stencil computations the shape can be expressed without
approximations, but in some cases approximations may vastly simplify the region.

## Usage

Stencil verification is done via the `camfort` command line tool. There are three
main actions: checking, inference, and synthesis. 

### Checking

Checking is the essential mechanism for verification. It takes your project or
source file and checks the annotations with respect to the stencil computations.
It does not complain if there are stencil assignments in the code that are not annotated.

As long as you are willing to write annotations manually, this is the only action you will need.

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

The error contains the line number and character position of the error. In this case it runs from character 5 to character 33 on line 7.

### Inference

Inference is a mechanism to help you integrate annotations into a project and
help you figure out what complicated specifications should be.

Given source code, this action computes the specifications for all stencil computations and reports back to the command line.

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
$ camfort stencils-synth stencil-example.f90 dest/stencil-example.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Synthesising stencil specs for "stencil-example.f90"


Writing refactored file to: dest/stencil-example.f90
Writing dest/stencil-example.f90
```
