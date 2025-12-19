# Verifying units-of-measure

The closest things to units-of-measure in programming is types. Although many
modern languages provide elaborate type systems, few provide facilities to
capture units-of-measure in code as a safety measure.

CamFort provides _comment_ based annotations on variable declarations to
optionally give them units and is able to check the source tree for consistency
of formulae.

## Syntax

There are two main forms of annotations. One for associating units to unit
declarations referred as **unit specifications** and one for assigning names
to complicated derived units referred as **unit declarations**.

All annotations are embedded in comments. In the examples below, the annotations
are used with `!` character, i.e. Fortran 90 style comments, but feel free to
change it according to appropriate Fortran specification.

An importing part of syntax to remember is that `=` must always be the first
character of the comment if it is an annotation, this makes CamFort's life
easier and provides a visual clue to the programmer as to what is an annotation
and what is not.

### Unit specifications

The general syntax is

```
!= unit <unit> :: <variable>
```

where `<unit>` can be a base or derived unit, and `<variable>` is the variable
the unit is attached to.

Unit specifications occur before the variable declaration in the source code and
there can be no Fortran statements between the specification and the
declaration. Here are some examples:

This is correct:

```fortran
!= unit kg :: m
real :: m
```

So is this (specifying differing units for a number of variables which have been declared all together):

```fortran
!= unit kg :: m
!= unit s :: t
real :: m, t
```

But the following is **malformed** because between declaration of `t` and its
unit specification, there is another declaration i.e. declaration of variable m.

```fortran
!= unit kg :: m
!= unit s :: t
real :: m
real :: t
```

In the absence of unit aliases, unit specifications implicitly declares that
unit. This means it is up to the programmer to use units consistently. Since
CamFort have no inherent understanding of what units there are it would
treat `kg` and `kilogram` as different entities if they are used inconsistently.

### Unit aliases

Combining base units can easily lead to unreadable units, so we provide an
annotation that generates user friendly and reusable names for common derived
units.

The syntax for units aliases is

```
!= unit :: <alias> = <unit>
```

Again `<unit>` is a base or derived unit and `<alias>` is a case insensitive
identifier that can later be used as `<unit>` or one of its constituents.

As long as the alias is within the same program unit as its reference, it can
be placed anywhere.

Examples usage:

```fortran
program kinetic_energy
  != unit :: joule = kg m**2 / s**2

  != unit kg :: mass
  != unit m / s :: velocity
  integer :: mass = 4.2, velocity = 2.4

  != unit joule :: kinetic
  real :: kinetic

  kinetic = 0.5 * mass * velocity**2
end program kinetic_energy
```

### Unit derivation

Units may appear in base or derived forms. A base unit is a case insensitive
series of characters. A derived unit is a combination of base, or aliased
derived units.

Units may be combined with similar operators used in Fortran expressions. For
division `/`, power `**`, and juxtaposition of units (i.e. with whitespace in between) or `*`
for multiplication. So a derived unit representing _Joule_ would be `kg m**2 / s**2`
(or, if you prefer `kg * m**2 / s**2`).
Parentheses can be used for clarification.

The formal description of the grammar is

```
UNIT ::= 1
       | id
       | UNIT UNIT
       | UNIT * UNIT
       | UNIT / UNIT
       | UNIT ** n
       | UNIT ** ( n / n )
       | ( UNIT )
```

where `1` is special unit to signify a scalar, `id` is a case insensitive series
of characters, and `n` is an integer.

## Usage

CamFort offers four commands for units-of-measure checking, namely
`units-check`, `units-suggest`, `units-infer`, and `units-synth`. Only
`units-check` is necessary for the core verification function. The other three
eases the process of integrating annotations within large projects.

### Checking

Verification happens using `units-check` command. It requires a project
directory or a source file as its input and checks the code against the present
annotations. The command syntax is as follows:

```
$ camfort units-check <src dir/file>
```

Below is an example of a unit-wise inconsistent source code due to the way
distance is calculated from acceleration.

```fortran
$ cat distance_calc.f90
program distance_calc
  != unit m :: x
  != unit s :: time
  != unit m / s**2 :: acceleration
  integer :: acceleration, time, distance
  distance = acceleration * time
end program distance_calc

$ camfort units-check distance_calc.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Checking units for "distance_calc.f90"

distance_calc2.f90: inconsistent units of measure
distance_calc2.f90: Caused by at least one of the following terms:
distance_calc2.f90: line (5,14): distance_calc_acceleration1
distance_calc2.f90: line (5,28): distance_calc_time2
distance_calc2.f90: checked 3 user variables
```

For this example CamFort detects the inconsistency and reports back the variables
that might be involved in the inconsistency. Right now the output involves a
fully qualified name such as `distance_calc_acceleration1`, but we are looking
into simplifying that. This localisation is not very helpful in such a contrived
example, but can quickly help to debug errors in large projects.

### Suggestion

CamFort does not need manual annotation of all declared variables that carry
units. CamFort provides `units-suggest` command to give a minimal set of
variables in the project that requires annotation. We call these set of
variables _critical variables_. The syntax for the command is

```
$ camfort units-suggest <src dir/file>
```

In large projects, we observed that around 10% of the variables ever need
annotation and the rest can be inferred.

Example usage:

```
$ cat distance_calc.f90
program distance_calc
  integer :: speed, time, distance
  distance = speed * time
end program distance_calf

$ camfort units-suggest distance_calc
CamFort 0.802 - Cambridge Fortran Infrastructure.
Inferring critical variables for units inference in directory "distance_calc.f90"

distance_calc.f90:
distance_calc.f90: Critical variables: distance,speed
```

## Literals Mode (Default: Mixed)

CamFort provides three modes for handling numeric literals:

- **Mixed** (default): `0` and `0.0` are polymorphic (can have any units). All other literals are monomorphic.
- **Poly**: All literals are polymorphic.
- **Unitless**: All literals are unitless.

Specify the mode with `-l` or `--units-literals`:
ash
$ camfort units-suggest -l mixed <src dir/file>    # Mixed (default)
$ camfort units-suggest -l poly <src dir/file>     # Polymorphic
$ camfort units-suggest -l unitless <src dir/file> # UnitlessIf `-l` is not specified, mixed mode is used by default.

### Inference

Once the critical variables are annotated, CamFort can infer and report back
what all variables involved in equations with the critical variables have as
their units. The command for this utility is `units-infer`. The syntax for
the command is

```
$ camfort units-infer <src dir/file>
```

Inference would also report back inconsistencies like `units-check` if it
can't deduce a consistent set of units.

Here's an example of inference:

```
$ cat distance_calc.f90
program distance_calc
  != unit m / s :: speed
  != unit m :: distance
  integer :: speed, time, distance
  distance = speed * time
end program distance_calf

$ camfort units-infer distance_calc.f90
CamFort 0.802 - Cambridge Fortran Infrastructure.
Inferring units for "distance_calc.f90"

distance_calc3.f90:
((4,3),(4,34))	unit (m / s) :: speed
((4,3),(4,34))	unit (s) :: time
((4,3),(4,34))	unit (m) :: distance
distance_calc3.f90: checked/inferred 3 user variables
```

### Synthesis

If you are happy with the inferences made using `units-infer`, then
`units-synth` can take the project and insert all inferred annotations back
to the source files reducing the effort it takes to copy all inferences back
to the source tree. The syntax for this operation is

```
$ camfort units-infer <src dir/file> <dst dir/file>
```

It is possible to set the destination to the source so that the related files in
the original project are overwritten.

Note that this process preserves the rest of the source with its original
formatting.
