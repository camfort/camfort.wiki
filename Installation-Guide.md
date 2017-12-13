# Installation Guide

The following installation methods are tested on the following:

| OS              | Version              | Last tested version | Condition |
|-----------------|----------------------|---------------------|-----------|
| macOS           | Sierra               | 0.904               | Working   |
| Ubuntu          | Trusty               | 0.904               | Working   |

If you find that _any_ of the methods doesn't work please open an issue. If you try it on a system/version and it works, please let us know so that we can update the guide.

## Automatic dependency handling

### Mac OS

Using Homebrew do the following:

Stable version:

```
$ brew install camfort/camfort/camfort
```

Cutting edge development version:

```
$ brew install --HEAD camfort/camfort/camfort
```

## Manual dependency handling

### Dependencies

As of version 0.903, CamFort requires at least version **4.5** of Z3. Most (Linux) central repositories are lagging behind in this. You may obtain a copy of latest Z3 from their [repository](https://github.com/Z3Prover/bin).

CamFort requires at least version 2.5 of the [FLINT library](http://www.flintlib.org/), which may be installed from source or from a package manager in some distributions.

#### Mac OS

```
$ brew install gsl pcre gmp z3 flint
```

#### Ubuntu

```
$ apt-get install liblapack-dev libflint-dev libgf2x-dev libmpfr-dev libntl-dev
```

See dependency notice for Z3 above.

#### CentOS

```
$ yum install lapack-devel gmp-devel mpfr-devel
```

Flint will need to be installed from source.

See dependency notice for Z3 above.

### Stable version

#### Binary

You can always obtain the latest Camfort releases from this website: https://github.com/camfort/camfort/releases

You can obtain the older CamFort release 0.904 in binary form for:

| OS | sha256 |
|----|--------|
| [MacOS x64](https://github.com/camfort/camfort/releases/download/v0.904/camfort-0.904-x64-macOS.tar.gz) | f61ac59b51865b326f4143be10407a516a62fbb916842844c801b48ee2c804a1 |


#### Cabal

```
$ cabal install camfort
```

### Development version

This is the cutting edge version that should work but may occasionally have bugs.

First obtain the source for development version by cloning the repository:

```
$ git clone git@github.com:camfort/camfort.git
$ cd camfort
```

#### Using Stack (preferred way)

Stack is a great way to manage Haskell projects in development. Learn more on obtaining Stack on their [Github page](https://www.github.com/commercialhaskell/stack).

Our Stack setup requires [fortran-src](https://github.com/camfort/fortran-src) to be copied in the parent directory of CamFort.

```
$ stack setup
$ stack build
```

Use `stack exec camfort` to run within this directory.

To build a profiling version use

```
$ stack build --enable-executable-profiling --enable-library-profiling --ghc-options="-fprof-auto -rtsopts"
```

#### Using cabal

First you need to obtain the latest version Cabal and Glasgow Haskell Compiler.

Then due Cabal's lack of handling build-tools, you need to install Happy parser and Alex lexer generators as follows:

```
$ cabal install happy alex
```

Now you can build CamFort like so:

```
$ cabal sandbox init
$ cabal install --only-dependencies
$ cabal build exe:camfort
$ cabal install
```

Use `cabal exec camfort` to run within this directory.

## Troubleshooting

* "I have linking problems with iconv". Some Mac OS configurations have problems due to multiple installations of libiconv. There is some very useful advice here: http://blog.omega-prime.co.uk/?p=96
