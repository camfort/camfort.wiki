# Installation Guide

The following installation methods are tested on the following:

| OS              | Version              | Condition          |
|-----------------|----------------------|--------------------|
| Mac OS          | Yosemite             | Working            |
| Mac OS          | El Capitan           | Working            |
| Ubuntu          | 16.04                | Working            |
| CentOS          | 7                    | Working            |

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

#### Mac OS

```
$ brew install gsl pcre gmp z3
```

#### Ubuntu

```
$ apt-get install liblapack-dev z3
```

You might need to use a personal package archive (PPA) for Z3 if you are
running 14.04 or earlier (such as `hvr/z3`).

#### CentOS

```
$ yum install lapack-devel z3
```

### Stable version

#### Binary

You can always obtain the latest Camfort releases from this website: https://github.com/camfort/camfort/releases

You can obtain the older CamFort release 0.804 in binary form for: 

| OS | sha256 |
|----|--------|
| [Linux x64](https://github.com/camfort/camfort/releases/download/v0.804/camfort-Linux-x64.tar.gz) | d59b2762f1fe2e355d08c528e665032760f0ae82727ec61b20c170ef0d99d242 |
| [MacOS x64](https://github.com/camfort/camfort/releases/download/v0.804/camfort-MacOS-x64.tar.gz) | d4479692f4d993c0f3468273341c94b89a068d85cdca7111978e8a9856037630 |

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

#### Using stack (preferred way)

Stack is a great way to manage Haskell projects in development. Learn more on obtaining Stack on their [Github page](https://www.github.com/commercialhaskell/stack).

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
