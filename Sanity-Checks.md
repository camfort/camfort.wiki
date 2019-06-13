# Sanity Checks

These all have a similar form of invocation, e.g.:

```
camfort array-check [options] <file-or-directory>
```

where options include
* `--snippets`: if a message with a code location is shown, also display the code 'snippet' in question.
* `-F<version>`: force parsing under the given Fortran version, e.g. `-F77`, `-F95` or `-F03` instead of guessing based on the filename.
* `-I<directory>`: search for precompiled '[fsmod](https://github.com/camfort/camfort/wiki/fsmod)' files in the given directory, to obtain information about Fortran90-style modules that may be used.

## array-check

* Looks for inefficient usage of loop variables in array subscripts. Since Fortran arrays are column-major order, the most frequently-changing variable should come first in the list of subscripts, for best performance.
* Tries to identify any cases where an array is subscripted by a list of indices that fails to include a currently active loop variable (induction variable). This would imply potentially redundant computation, possibly a copy-paste error.

## alloc-check

* Checks if `ALLOCATE` and `DEALLOCATE` statements are balanced and in LIFO order.

## fp-check

* Finds all cases where `==` or `/=` are used on floating-point numbers, a potential source of numerical instability.

## use-check

* Finds `USE` statements that are missing the `ONLY` qualifier.
* Finds redundant `USE` statements for the same module.
* Finds unused names that are imported from other modules.

## implicit-none and implicit-none-all

* Checks that `IMPLICIT NONE` is correctly specified throughout all program units in the file.
* The first variant applies the rules of program structure and only ensures that there is minimal coverage.
* The second variant insists that every single program unit must have `IMPLICIT NONE` even if it is contained within another program unit.

