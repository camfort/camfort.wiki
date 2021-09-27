*(Last updated 2021-09-27 for CamFort 1.1.1.)*

[ghcup]: https://www.haskell.org/ghcup/
[MSYS2]: https://www.msys2.org/

We use [MSYS2] for a building platform, and [ghcup] for GHC. They're well-behaved, and with some preparation, the main build process is trivial (& identical to that on Linux). This page guides you on setting up your system for Haskell development via MSYS2 and ghcup.

# Quick guide (Cabal)
With MSYS2 and GHC installed, install required C libraries (prefix with `${MINGW_PACKAGE_PREFIX}-`):

  * `openblas`
  * `lapack`
  * `flint`

Now see [Configuring Cabal on ghcup][].

If configured correctly, `cabal build` should Just Work.

# Full development platform installation guide
This is what we'll walk through:

  1. Install MSYS2 & CamFort required foreign (C) libraries
  2. Install ghcup & the GHC version you want
  3. Build

## Install MSYS2 & foreign libraries
Download the [MSYS2] installer and run it. Install anywhere you'd like.

MSYS2 comes with a number of "environments" or "subsystems" [(MSYS2 documentation)](https://www.msys2.org/docs/environments/), which allows easy support of multiple toolchains. You'll need to pick one to use. We'll use `MINGW64`, the 64-bit MinGW toolchain (the default). You could alternatively use `CLANG64`, which is a 64-bit LLVM-based toolchain. *(GHC support for LLVM-based building on Windows is flaky as of Sept 2021, however.)*

Open an MSYS2 terminal using the shortcut for your wanted environment. *(If not in your Start menu, you may have to go into the install directory.)* CamFort only depends on one foreign library `flint`, but we also need `lapack` and `openblas` for a dependency (hmatrix). The full package names are dependent on your environment, but it's provided in an environment variable, so run the following:

```sh
pacman -Sy \
  ${MINGW_PACKAGE_PREFIX}-flint \
  ${MINGW_PACKAGE_PREFIX}-lapack \
  ${MINGW_PACKAGE_PREFIX}-openblas
```

## Install ghcup & GHC
Head to [ghcup] and **in your MSYS2 shell, run the command provided for Windows Subsystem for Linux**. On 2021-09-27, that was:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
```

This also installs the recommended version of GHC. If you want a different one, run `ghcup install --set ghc [version]`.

Now see [Configuring Cabal on ghcup][].

## Build
Obtain the CamFort source code. Easiest is probably via Git (install with `pacman -S git`):

```sh
git clone https://github.com/camfort/camfort
cd camfort
```

Now you're in the CamFort repo directory, build.

    cabal build

You can now run CamFort via `cabal run`. Or, run `cabal install` then use the executable directly. See Cabal documentation for further info.

# General
## Configuring Cabal on ghcup (on pre-installed MSYS2)
[Configuring Cabal on ghcup]: #configuring-cabal-on-ghcup-on-pre-installed-msys2
ghcup usually wants to install its own version of MSYS2, and configures Cabal for it. That means Cabal won't look in the right place for libraries. Add the following to your Cabal config (default `$APPDATA/cabal/config`):

```cabal
extra-lib-dirs: [install-root]/$MSYSTEM_PREFIX/lib
```

You need to expand that environment variable out **and** use `C:/x/y/z`-style paths: forward or backward slash OK, but starting with a `/` is disallowed. You can get your install root by running `cygpath -m /` (handy for CI setups!). For example, using the default MSYS2 install path and in the MINGW64 environment:

```cabal
extra-lib-dirs: C:/msys64/mingw64/lib
```

Note that you have to fix this in the config file, not via an `--extra-lib-dirs` flag, because that applies to the top-level package only and not dependencies, so hmatrix won't be able to find its required foreign libraries.