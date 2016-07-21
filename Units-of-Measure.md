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

### Unit specifications

The general syntax is

```
!= unit <unit> :: <variable>
```

where `<unit>` can be a base or derived unit, and `<variable>` is the variable
the unit is attached to.

Note that the comment character (i.e. `!` above) needs to be changed according
to whatever Fortran version is being used.

Also note that `=` must always be the first character of the comment, this
makes CamFort's life easier and provides a visual clue to the programmer as to
what is an annotation and what is not.

Unit specifications occur before the variable declaration in the source code and
there can be no Fortran statements between the specification and the
delcaration. Here are some examples:

This is correct:

```fortran
!= unit kg :: m
real :: m
```

So is this:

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

In the absence of unit alises, unit specifications implicitly declares that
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
identifier that can later be used as `<unit>` or one of its constitutents.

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
division `/`, power `**`, and whitespace for multiplication. So a derived
unit representing _Joule_ would be `kg m**2 / s**2`. Parantheses can be used
for clarification.

The formal description of the grammar is

```
UNIT ::= 1
       | id
       | UNIT UNIT
       | UNIT / UNIT
       | UNIT ** n
       | UNIT ** ( n / n )
       | ( UNIT )
```

where `1` is special unit to signify a scalar, `id` is a case insensitive series
of characters, and `n` is an integer.
