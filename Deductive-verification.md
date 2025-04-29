CamFort provides features for doing "deductive verification" whereby first-order logic specifications of pre- and
post-conditions on program units, and invariants on loops, can be specified and automatically checked. For example,
consider the following simply code (in `samples/invariants/angle.f90`) that converts degrees to radians:
```
program degrees
  implicit none

  real, parameter :: deg = -45
  real rad

  rad = toRad(deg)
  print *, rad

contains

  != static_assert pre("deg >= 0" & "deg <= 360")
  != static_assert post("toRad >= 0" & "toRad <= 6.284")
  real function toRad(deg)
    real deg
    real, parameter :: pi = 3.14159265358979323864
    toRad = 2 * pi * (deg/360)
  end function toRad
end program degrees
```
Here we have asserted that assuming a pre-condition that the `deg` input is between `0` and `360` inclusive, then we should have the post-condition satisfied that `toRad` is between `0` and `6.284`. We can then verify that the program satisfies these specifications using CamFort by running:
```
$ camfort invariants-check samples/invariants/angle.f90
...
Result... OK:
Program unit 'torad': verified!
```
There are more examples in the [samples](https://github.com/camfort/camfort/tree/master/samples/invariants) directory.
