# Setting up the build environment for 64-bit build

CamFort can be built using an [msys2](https://msys2.github.io/) environment. This should be set up before attempting to build the CamFort binaries.  These instructions are for building 64-bit and 32-bit binaries in a 64-bit Windows environment.

1. Download the msys2 installer from https://msys2.github.io/ and install to `c:\msys64`
2. Open the msys2 terminal and use `pacman` to install dependencies
```
    pacman -S msys/tar mingw-w64-x86_64-toolchain mingw32/mingw-w64-i686-make msys/make msys/wget msys/perl msys/unzip msys/git mingw-w64-i686-toolchain
```
3. Create a directory for sources `mkdir /c/camfort-repos`

4. Create an installation directory `mkdir /c/install-64`

5. Download GHC. You need at least version 8.0.1
```
    cd /c/camfort-repos
    wget http://downloads.haskell.org/~ghc/8.0.1/ghc-8.0.1-x86_64-unknown-mingw32.tar.xz
    tar Jxf ghc-8.0.1-x86_64-unknown-mingw32.tar.xz
```

6. Download cabal and put the binary in the GHC bin directory
```
    cd /c/camfort-repos/
    wget https://www.haskell.org/cabal/release/cabal-install-1.24.0.0/cabal-install-1.24.0.0-x86_64-unknown-mingw32.zip
    cd /c/camfort-repos/ghc-8.0.1/bin
    unzip /c/camfort-repos/cabal-install-1.24.0.0-x86_64-unknown-mingw32.zip
```
7. Set your path to include GHC and the cabal install directory
```
    export PATH=/c/camfort-repos/ghc-8.0.1/bin/:/c/Users/acr31/AppData/Roaming/cabal/bin:$PATH
```
8. Install OpenBLAS
```
    cd /c/camfort-repos
    git clone https://github.com/xianyi/OpenBLAS.git
    cd OpenBLAS
    make
    make PREFIX=/c/install-64 install
    cp libopenblas.dll /c/install-64/bin
```
9. Install hmatrix. You need a version newer than 0.17. This might involve building from source
```
    cabal update
    git clone https://github.com/albertoruiz/hmatrix.git
    cd hmatrix/packages/base
    cabal install --flags=openblas --extra-include-dirs="c:\\install-64\include" --extra-lib-dirs="c:\\install-64\lib" --extra-lib-dirs="C:\\msys64\\mingw64\\lib\\gcc\\x86_64-w64-mingw32\\5.3.0"
```
10. Install alex and happy
```
    cabal install happy
    cabal install alex
```
# Compiling Camfort

1. Install camfort 64-bit
```
    git clone https://github.com/camfort/camfort.git
    cd camfort
    git checkout v0.804
    cabal install --flags=openblas --extra-include-dirs="c:\\install-64\include" --extra-lib-dirs="c:\\install-64\lib" --extra-lib-dirs="C:\\msys64\\mingw64\\lib\\gcc\\x86_64-w64-mingw32\\5.3.0"
```
2. Copy the relevant binaries and package
```
    cp /c/Users/acr31/AppData/Roaming/cabal/bin/camfort.exe /c/install-64/bin
    cp /c/msys64/mingw64/bin/libgcc_s_seh-1.dll /c/install-64/bin
    cp /c/msys64/mingw64/bin/libwinpthread-1.dll /c/install-64/bin
    cp /c/msys64/mingw64/bin/libgfortran-3.dll /c/install-64/bin
    cp /c/msys64/mingw64/bin/libquadmath-0.dll /c/install-64/bin
    cd /c/install-64/bin
    zip ../camfort-Windows-x64.zip *
```
# Setting up the build environment for 32-bit build

These steps rely on the 64-bit build too so make sure you've done that first.

1. Open a 32-bit msys2 shell and create 32-bit source and install directories
```
   mkdir /c/camfort-repos/32
   mkdir /c/install-32
```
2. Install GHC
```
   cd /c/camfort-repos/32
   wget http://downloads.haskell.org/~ghc/8.0.1/ghc-8.0.1-i386-unknown-mingw32.tar.xz
   tar Jxf ghc-8.0.1-i386-unknown-mingw32.tar.xz
```
3. Install Cabal
```
    cd /c/camfort-repos/32
    wget https://www.haskell.org/cabal/release/cabal-install-1.24.0.0/cabal-install-1.24.0.0-i386-unknown-mingw32.zip
    cd /c/camfort-repos/32/ghc-8.0.1/bin
    unzip /c/camfort-repos/32/cabal-install-1.24.0.0-i386-unknown-mingw32.zip
```
4. Install OpenBLAS
```
    cd /c/camfort-repos32
    git clone https://github.com/xianyi/OpenBLAS.git
    cd OpenBLAS
    make
    make PREFIX=/c/install-32 install
    cp libopenblas.dll /c/install-32/bin
```
5. Set your path
```
    export PATH=/c/camfort-repos/32/ghc-8.0.1/bin/:/c/Users/acr31/AppData/Roaming/cabal/bin:$PATH
```
6. Get hmatrix source
```
    cd /c/camfort-repos/32
    git clone https://github.com/albertoruiz/hmatrix.git
    cd hmatrix/packages/base
```
7. Change hmatrix dll dependency in hmatrix.cabal from `libgcc_s_seh-1.dll` to `libgcc_s_dw2-1.dll`

8. Install hmatrix
```
    cabal install --flags=openblas --extra-include-dirs="c:\\install-32\include" --extra-lib-dirs="c:\\install-32\lib" --extra-lib-dirs="C:\\msys64\\mingw32\\lib\\gcc\\i686-w64-mingw32\\5.3.0"
```
# Building Camfort 32-bit

1. Download source
```
    cd /c/camfort-repos/32
    git clone https://github.com/camfort/camfort.git
    cd camfort
    git checkout v0.804
```
2. Update hmatrix dependency in camfort.cabal to 0.18

3. Install Camfort. Note that since we are building with a 32-bit GHC we can only access 4Gb of RAM. This is not enough for the optimiser to run so we need to compile `-O0`
```
    cabal install --flags=openblas --extra-include-dirs="c:\\install-32\include" --extra-lib-dirs="c:\\install-32\lib" --extra-lib-dirs="C:\\msys64\\mingw32\\lib\\gcc\\i686-w64-mingw32\\5.3.0" --ghc-options="-O0"
```
4. Package binaries
```
    cp /c/Users/acr31/AppData/Roaming/cabal/bin/camfort.exe /c/install-32/bin
    cp /c/msys64/mingw32/bin/libgcc_s_dw2-1.dll /c/install-32/bin/
    cp /c/msys64/mingw32/bin/libwinpthread-1.dll /c/install-32/bin/
    cp /c/msys64/mingw32/bin/libgfortran-3.dll /c/install-32/bin
    cp /c/msys64/mingw32/bin/libquadmath-0.dll /c/install-32/bin
    cd /c/install-32/bin
    zip ../camfort-Windows-x86.zip *
```