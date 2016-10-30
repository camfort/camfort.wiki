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

Download the ghc sources and configure for the target architecture. Create a build.mk from the sample and set HADDOCK_DOCS = NO.

    ./configure --target=powerpc64-linux-gnu --prefix=$PREFIX LDFLAGS="-L$PREFIX/lib"

Try to compile. This will fail in libraries/terminfo. As far as I can see GHC is not passing the LDFLAGS option down the tree.  I fixed this by hardcoding LDFLAGS in libraries/terminfo/configure.ac (replace $PREFIX with your real prefix):

    LD_FLAGS="-L$PREFIX/lib"

Rerun the build in the libraries/terminfo directory

    autoconf
    make clean
    ./configure --target=powerpc64-linux-gnu --prefix=$PREFIX
    make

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