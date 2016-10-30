# Build environment

You need to install a cross compiling gcc and binutils:

    sudo apt-get install gcc-5-powerpc64-linux-gnu

There are good instructions for building a cross-compiling GHC here: https://ghc.haskell.org/trac/ghc/wiki/Building/CrossCompiling

Download the ghc sources and configure for the target architecture:

    ./configure --target=powerpc64-linux-gnu

Create a build.mk from the sample and set HADDOCK_DOCS = NO

Configure cabal to split on arch/os as per the cross compiling GHC instructions

# Cross compile ncurses and install it

    wget https://ftp.gnu.org/pub/gnu/ncurses/ncurses-6.0.tar.gz
    tar zxvf ncurses-6.0.tar.gz
    cd ncurses-6.0
    ./configure --target powerpc64-linux-gnu --prefix=[ppcinstalllocation] --with-termlib CPPFLAGS=-P
    make
    make install

# Compile camfort

    git clone https://github.com/camfort/camfort.git

...work in progress...