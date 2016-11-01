# Choose a local installation location

    PREFIX=/home/acr31/ppc64

# Build environment

You need to install a cross compiling gcc and binutils:

    sudo apt-get install gcc-5-powerpc64-linux-gnu

There are good instructions for building a cross-compiling GHC here: https://ghc.haskell.org/trac/ghc/wiki/Building/CrossCompiling

# Cross compile ncurses and install it

GHC depends on a native version of ncurses. You need to compile --with-termlib because otherwise ncurses doesn't provide the library files the ghc wants. You also need -P on CPPFLAGS. 

    wget https://ftp.gnu.org/pub/gnu/ncurses/ncurses-6.0.tar.gz
    tar zxvf ncurses-6.0.tar.gz
    cd ncurses-6.0
    ./configure --target powerpc64-linux-gnu --prefix=$PREFIX --with-termlib CPPFLAGS=-P
    make
    make install

# Build GHC

Download the ghc sources and configure for the target architecture. Create a build.mk from the sample and set HADDOCK_DOCS = NO and Stage1Only = YES.

    ./configure --target=powerpc64-linux-gnu --prefix=$PREFIX
    make

The build will then fail when compiling terminfo because it can't find the ncurses library. I couldn't work out a way to get the build system to propagate the LDFLAGS and CFLAGS options into the terminfo build: I think the built-in cabal is swallowing them. Instead let the build fail and then copy and paste the cabal/configure command that failed and manually add -L$PREFIX/lib to LDFLAGS and --extra-lib-dirs and add -I$PREFIX/include to CFLAGS and --extra-include-dirs.

Let this run, ignore the warning about unrecognised --with-compiler flag, and then run make again.

Configure cabal to split on arch/os as per the cross compiling GHC instructions i.e. home/.cabal/config should contain:

    install-dirs user
      -- prefix: /home/acr31/.cabal
      -- bindir: $arch-$os/$prefix/bin
      -- libdir: $arch-$os/$prefix/lib
      -- libsubdir: $arch-$os/$pkgid/$compiler
      -- libexecdir: $arch-$os/$prefix/libexec
      -- datadir: $arch-$os/$prefix/share
      -- datasubdir: $arch-$os/$pkgid
      -- docdir: $arch-$os/$datadir/doc/$pkgid
      -- htmldir: $docdir/html
      -- haddockdir: $htmldir

# Compile camfort

    git clone https://github.com/camfort/camfort.git

...work in progress...