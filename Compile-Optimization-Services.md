Here are some instructions for compiling Optimization Services (on Linux):

1. Download OS: `svn co ​https://projects.coin-or.org/svn/OS/stable/2.10`
2. Go to ThirdParty folder and execute: 
`cd ASL && ./get.ASL && cd ../Blas && ./get.Blas && cd ../Glpk && ./get.Glpk && cd ../Lapack/ && ./get.Lapack && cd ../Metis && ./get.Metis && cd ../Mumps ./get.Mumps`
3. If you want to use the HSL libraries with IPOPT, _request the source files _(not the binaries) fom http://www.hsl.rl.ac.uk/ipopt/. Copy the coinhsl folder (including subfolders include and lib) to the folder ThirdParty/HSL. 
4. Not needed in all cases (only if related problems occur during compilation): Add #undef strtod after `#include asl.h` in `Couenne/src/readnl/readnl.cpp`.
5. Run 
`./configure --enable-shared --prefix=/opt/OS-2.10 COIN_SKIP_PROJECTS="DyLP SYMPHONY Bonmin Couenne" `
Add `--enable-debug for creating a version for debugging`. Replace `/opt/OS-2.10` with the path to where you want to install the libraries and executables.
6. Run `make` or `make -j8` to compile using eight treads.
7. Run `make install` (may need sudo, depending on where you want to install the files).


## Fixes for IPOPT random number generator compilation errors

See https://list.coin-or.org/pipermail/ipopt/2015-July/004087.html

