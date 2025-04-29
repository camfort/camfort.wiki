# CamFort

CamFort is a verification and refactoring tool for Fortran providing:

 * analyses for gathering data on the programming patterns
 * automatic refactoring for improving the code quality
 * verification of program properties

CamFort works with existing tool-chains using annotations embedded in comments within your existing codebase. If you want to hear about updated on CamFort then please sign-up to the [mailing list](https://lists.cam.ac.uk/mailman/listinfo/cl-camfort).

## Usage

[Unit-of-measure verification](https://github.com/camfort/camfort/wiki/Units-of-Measure) allows you to annotate Fortran source code with
units of variables and can automatically check whether units are consistently
used and report back where it went wrong if they are inconsistent.

[Stencil verification](https://github.com/camfort/camfort/wiki/Stencil-Computation) allows you to describe and verify the access patterns your code makes over arrays in order to catch array indexing errors.

Common block and equivalence refactoring allows you to remove deprecated idioms from your code.

Many [sanity checks](https://github.com/camfort/camfort/wiki/Sanity-Checks) are available, these look through your code for common mistakes, possible inefficiencies or hints of a potential problem.

[Deductive verification](https://github.com/camfort/camfort/wiki/Deductive-verification) allows to to specify pre and post conditions as first-order logic specifications and have them automatically checked.

If you are analysing a large Fortran project with multiple Fortran90-style modules, then please read information about [fsmod](https://github.com/camfort/camfort/wiki/fsmod) files.

## Technical

For obtaining CamFort, see the [relevant section of the readme](https://github.com/camfort/camfort#obtaining). For building from source, see [Building](https://github.com/camfort/camfort/wiki/Building).