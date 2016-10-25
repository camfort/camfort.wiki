# Build environment

You need to install a cross compiling gcc and binutils:

    sudo apt-get install gcc-5-powerpc64-linux-gnu

There are good instructions for building a cross-compiling GHC here: https://ghc.haskell.org/trac/ghc/wiki/Building/CrossCompiling

Download the ghc sources and configure for the target architecture:

    ./configure --target=powerpc64-linux-gnu

Create a build.mk from the sample and set HADDOCK_DOCS = NO

Configure cabal to split on arch/os as per the cross compiling GHC instructions

# Compile camfort

    git clone https://github.com/camfort/camfort.git

...work in progress...