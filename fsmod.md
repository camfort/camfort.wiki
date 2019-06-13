# fsmod files

Many Fortran compilers have the concept of 'mod files' that store precompiled information about Fortran90 modules. We do a similar thing in our fortran-src library, and camfort extends that functionality. If you are analysing a large project then you should generate fsmod files in a manner that is similar to the way you generate mod files, except using our commands to do so instead.

## Basic fsmod generation

The basic level of Fortran analysis is performed by fortran-src, including understanding types and exported names, and that information can be precompiled into an fsmod file by invoking fortran-src:

```
fortran-src [options] -c <file>
```

This will generate a file with the same name but ending in the extension `.fsmod` in the same directory.

We often recommend moving the fsmod files into a central directory of some sort. Then you may refer to that central directory with the `-I` option, e.g.

```
fortran-src -I <fsmod-directory> -c <file>
```

And thus you may compile files that depend on other files, etc.

When you are using camfort functionality you may need to use special compilation commands that gather even more information about the file, specific to the needed analysis. For example, units analysis does a lot of extra work when compiling fsmod files. When doing units analysis you should generate fsmod files in the following way:

```
camfort units-compile [options] <file>
```

Again, the options include the typical ones such as `-I<directory>` to search for other fsmod files and `-F<version>` to force the parser to read a particular version of Fortran.
