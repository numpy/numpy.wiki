## Introduction

This is a survey of the build dependencies of numerical software on Windows.

Fast numerics need optimized libraries for
[BLAS](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) and
[LAPACK](https://en.wikipedia.org/wiki/LAPACK).   They also need a Fortran
compiler to make use of standard Fortran numerical libraries.

Most numerical programming development happens in Unix, and most open-source
software is cross-platform.  Building many numerical libraries needs a
Unix-like build system such as `make` and `autoconf`.

## Open-source numerical software

A selected list:

* [numpy and scipy](https://scipy.org) numerical libraries for Python
* [R](https://www.r-project.org) language for statistical computing
* [GNU Octave](https://www.gnu.org/software/octave) numerical computing
  language
* [Sage](http://sagemath.org) mathematics software system
* [Scilab](https://www.scilab.org) software for numerical computation
* [Julia](https://julialang.org) dynamic programming language for technical
  computing

All of these need to compile Fortran code and use BLAS / LAPACK libraries -
see below.

## Background

### Common compiler collections on Windows

#### Microsoft Visual Studio

See [Visual Studio page on Wikipedia](https://en.wikipedia.org/wiki/Microsoft_Visual_Studio).
This is the platform compiler for Windows.  Express edition is free to
download. Compiles C and C++, but Microsoft does not make a Fortran compiler.

See [MSVC and
Python](https://www.ps3cfw.com/cool.php?item=11172076) for a list
of MS Visual C versions and download links.

[Free x86 and AMD64 (x86-64) VC90 c-compilers for Python-2.7 are now available from Microsoft.](https://www.microsoft.com/en-us/download/details.aspx?id=44266)

#### Cygwin

[Cygwin](https://www.ps3cfw.com/cool.php?item=11172076) is a Unix-like environment on Windows.  It
includes the full GNU compiler collection and the Unix build tools.  gcc
compilers link against a C runtime in a Cygwin-specific DLL providing a POSIX
compatibility layer.  This can cause problems when different libraries compile
against different versions of the DLL.  It is easy to run into problems with
[multiple copies of the
DLL](https://cygwin.com/faq.html#faq.using.multiple-copies)

#### MinGW

See [MinGW page on Wikipedia](https://en.wikipedia.org/wiki/MinGW).

MinGW is a port of of the GNU compiler collection to Windows that links
against the Microsoft C runtime libraries.  It is 32-bit only.

#### MinGW-w64

See [MingGW-w64 sourceforge page](https://www.ps3cfw.com/cool.php?item=11172076) and
[section in MinGW wikipedia article](https://en.wikipedia.org/wiki/MinGW#MinGW-w64)

Another port of of the GNU compiler collection to Windows implementing
multilib (32- and 64- bit compilation from the same compiler).

Much younger than the MinGW project, and under rapid development.

#### Intel compilers

See [Intel C compilers](https://software.intel.com/en-us/c-compilers). Seem to
be somewhere upward of $1000 for Windows C compiler.

See the [Intel developer license
page](https://software.intel.com/en-us/articles/end-user-license-agreement).

The license that appears to apply to the Intel run-times, linked statically or
dynamically, is the [Intel EULA for software development
products](https://software.intel.com/en-us/license/eula-for-intel-software-development-products). See [this discussion](https://software.intel.com/en-us/forums/intel-visual-fortran-compiler-for-windows/topic/626497) for more detail.

Relevant clauses for us are:

> 4. Distribution of the Redistributables is also subject to the following
>    limitations: [...] (d) will provide the Redistributables subject to a
>    license agreement that prohibits disassembly and reverse engineering of
>    the Redistributables except in cases when you provide Your Product
>    subject to an open source license that is not an Excluded License, for
>    example, the BSD license, or the MIT license, (e) will indemnify, hold
>    harmless, and defend Intel and its suppliers from and against any claims
>    or lawsuits, including attorney's fees, that arise or result from Your
>    modifications, derivative works or Your distribution of Your Product.

"Redistributables" does cover run-time DLLs, and probably also applies to
statically linked object code - see
[discussion](https://software.intel.com/en-us/forums/intel-visual-fortran-compiler-for-windows/topic/626497).

With this license, distributing our binaries under a BSD license, we don't
have to add the disassembly clause to the license agreement, but we do have to
pay Intel's legal fees if someone sues Intel because of a problem in Numpy /
Scipy.

Also see below for discussion of Intel Fortran compiler.

## BLAS / LAPACK libraries

See: [mingwpy discussion of BLAS / LAPACK](http://mingwpy.github.io/blas_lapack.html).

## Fortran

The options for a 64-bit Fortran compiler on Windows are:

* [Cygwin gfortran](https://cygwin.com/cygwin/packages/x86_64/gcc-fortran)
* MinGW-w64 gfortran
* [Intel Fortran](https://software.intel.com/en-us/fortran-compilers).  "From
  $849".  From [this forum
  discussion](https://software.intel.com/en-us/forums/intel-visual-fortran-compiler-for-windows/topic/626497),
  even libraries that are statically linked to the Intel Fortran runtime are
  covered by the same end-user license, and specifically, the developer
  distributing the binaries is liable for Intel's legal fees if Intel gets
  sued as a result of using the binary (see above).
* [Portland Group Visual Fortran](https://www.pgroup.com/products/pvf.htm).
  [Free license offer](https://www.pgroup.com/purchase/freepvf.php) for US and
  German academics until June 30th 2014. The [license for run-time
  files](https://www.pgroup.com/doc/LICENSE.txt) forces us to add a clause to
  our license forbidding disassembly of their run-times, and makes us liable
  for their legal fees if they are sued, making it very unattractive for open
  source development.  Standard cost appears to be $140 for a single seat
  Academic license.
* [Absoft](https://www.fortran.com/products-page) (from $289 academic, $697
  commercial).
* gfortran from [Fortran tools for
  Windows](https://www.fortran.com/products-page/compilers/fortrantools-for-windows)
* [NAG Fortran builder](https://www.nag.com/nag-fortran-builder)
* [Lahey Fortran](http://www.lahey.com/lf75/lf75.htm) - from $175 for
  an educational license for Lahey / GNU Fortran.
* [Simply Fortran](https://packages.simplyfortran.com) - GNU Fortran with an
  IDE and package manager.  It is free to download, but will disable some of
  the features of the IDE [after 30 days](https://simplyfortran.com/download)
  unless you register. Registration costs $99.  I (MB) emailed the
  support email on April 7 2016 to ask if SimplyFortran was able to link with
  the MSVC 2015 runtime (the MSVC version used to build Python 3.5), but have
  not yet had a reply.
* (At some point) [PGI LLVM Fortran
  compiler](https://www.llnl.gov/news/nnsa-national-labs-team-nvidia-develop-open-source-fortran-compiler-technology).
  Announced in November 2015, this "multi-year" project is expected to appear
  as a source code release by ["late
  2016"](https://lists.llvm.org/pipermail/llvm-dev/2015-November/092404.html).

If all Fortran code is compatible with Fortran 77, it is also possible to
compile the Fortran code with a C compiler by converting the Fortran code to C
with [f2c](https://en.wikipedia.org/wiki/F2c).

## Mixing Cygwin / MinGW and Visual Studio

Various problems can arise - see [OpenBLAS with
VS](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio) and [MSVC and MinGW DLLs](http://www.mingw.org/wiki/MSVC_and_MinGW_DLLs) for examples.

Applications and DLLs have to make sure that they do not use different MSVC
runtime libraries in the same process.

MinGW-w64 lacks intrinsic support for choosing MSVC run-times as a gcc option.
For example, Python 3.3 was compiled with MSVC 10 (VS 2010). A Python
extension will be in the same process as Python, and so will also need to link
against the MSVC 10 run-times.

The workaround is to create and patch the gcc specs file for the particular
MSVC runtime you want to link against.

## Unix-like build systems

* [Cygwin](https://www.cygwin.com) contains a full range of Unix build tools.
* [msys](http://www.mingw.org/wiki/MSYS) is "a collection of GNU utilities
  such as bash, make, gawk and grep to allow building of applications and
  programs which depend on traditionally UNIX tools to be present. It is
  intended to supplement MinGW and the deficiencies of the cmd shell."  MSYS
  can also be used with MinGW-w64. It contains make and autoconf and a minimal
  bash shell.
* [msys2](http://sourceforge.net/projects/msys2) is "an updated, modern
  version of MSYS, both of which are Cygwin (POSIX compatibility layer) forks
  with the aim of better interoperability with native Windows software."  It
  can install MinGW-w64 from its own package manager.

Another option is using cross-compilers like [MXE](http://mxe.cc).  MXE does
MinGW builds from Linux.

## An aside - finding DLLs

If a program tries to load a DLL called ``mylibrary.dll``, Windows has to
decide which directories it should search for ``mylibrary.dll``.

Applications and libraries often need to ship DLLs, and they need to make sure
the application / libraries finds the correct version.

One place that Windows looks for DLLs is on the system $PATH (the ``%PATH%``
variable in ``cmd.exe``, or ``$env:PATH`` in Powershell).  It is not safe in
general to put our own ``mylibrary.dll`` into some system directory like
``WINDOWS/system`` because another application may depend on a different
version of the DLL that is also called ``mylibrary.dll``.

For reference here is the [standard DLL search
algorithm](https://msdn.microsoft.com/en-us/library/ms682586.aspx#standard_search_order_for_desktop_applications).
See this [exploration of DLL search
settings](http://www.flounder.com/loadlibrary_explorer.htm) for more
explanation.

Alternative strategies for finding the right DLL are:

* Putting the required DLL in the same directory as the calling executable,
  assuming the standard search order is in place.
* Using the ``LOAD_WITH_ALTERED_SEARCH_PATH`` flag to the DLL loading call
  ``LoadLibraryEx``.  In this case you get the [alternate DLL search
  algorithm](https://msdn.microsoft.com/en-us/library/windows/desktop/ms682586.aspx#alternate_search_order_for_desktop_applications),
  which looks in the directory containing the loading DLL instead of the
  directory containing the calling executable.
* Setting an extra DLL search directory with
  [SetDllDirectory](https://msdn.microsoft.com/en-us/library/windows/desktop/ms686203.aspx).
  The Microsoft documentation on the
  [LoadLibraryEx](https://msdn.microsoft.com/en-us/library/windows/desktop/ms684179.aspx)
  call says this about ``SetDllDirectory``:

  > However, be aware that using SetDllDirectory effectively disables safe DLL
  > search mode while the specified directory is in the search path and it is
  > not thread safe.  If possible, it is best to use AddDllDirectory to modify a
  > default process search path.

  See the [standard DLL search
  algorithm](https://msdn.microsoft.com/en-us/library/ms682586.aspx#standard_search_order_for_desktop_applications)
  for more detail on safe DLL search mode.
* Adding a specific directory to the search path with
  [AddDllDirectory](https://msdn.microsoft.com/en-us/library/windows/desktop/hh310513.asp) (dead link).
  This only works for updated Windows 7 and later.
* Using [private
  assemblies](https://msdn.microsoft.com/en-us/library/windows/desktop/ff951638.aspx)
  to specify a set of DLLs specific to the application.

## Building installers for numerical libraries on Windows

### Numpy / scipy

See [Building numpy / scipy](https://www.scipy.org/scipylib/building) (dead link).

Standard Windows compile uses:

* MinGW or Cygwin for build tools
* ATLAS for BLAS / LAPACK
* MinGW or Cygwin for Fortran

Standard numpy and scipy binary releases on Windows use pre-compiled ATLAS
libraries and are 32-bit only because of the difficulty of compiling ATLAS on
64-bit Windows.  Because of the problem of locating DLLs, ATLAS is linked
statically.

### R

See [building R from
source](https://cran.r-project.org/doc/manuals/R-admin.html#Building-from-source)
and [R Windows
toolset](https://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset).

In the Windows toolset page, a typical quote:

> We have found that the build process for R is quite sensitive to the choice
> of tools: please follow our instructions exactly, even to the choice of
> particular versions of the tools

The R build depends on a customized set of [Windows tools for
R](https://cran.r-project.org/bin/windows/Rtools). These include [copies of
Cygwin command line
tools](https://cran.r-project.org/doc/manuals/R-admin.html#The-command-line-tools)
and a [copy of the MinGW-w64
toolchain](https://cran.r-project.org/doc/manuals/R-admin.html#The-MinGW_002dw64-toolchain)

So, R uses:

* MinGW / Cygwin copies for build tools
* [Copies of reference BLAS](https://cran.r-project.org/bin/windows/base/rw-FAQ.html#Can-I-use-a-fast-BLAS_003f)
* MinGW for Fortran

### Octave

See [Octave for Windows](https://wiki.octave.org/Octave_for_Microsoft_Windows)
and [Octave-forge Windows
directory](https://sourceforge.net/p/octave/code/HEAD/tree/trunk/octave-forge/admin/Windows/).

Octave [Windows binary releases on the main sourceforge
site](http://sourceforge.net/projects/octave/files/Octave%20Windows%20binaries/)
are behind compared with Mac (3.6.4 vs 3.8.0). The top of the Octave Windows
page says:

> GNU Octave is primarily developed on GNU/Linux and other POSIX conformal
> systems. The ports of GNU Octave to Windows use different approaches to get
> most of the original Octave and adapt it to Microsoft Windows idiosyncrasies
> (eg: dynamic libraries, file paths, permissions, environment variables, GUI
> system, etc). Bear this in mind and don't panic if you get unexpected
> results.

There is a [current Octave build for
windows](http://article.gmane.org/gmane.comp.gnu.octave.maintainers/38124) (dead link)
using the [MXE cross compiler](http://mxe.cc).

Tools, BLAS and Fortran use are a little confusing across the range of Octave
builds:

* There appear to be Octave builds with MinGW, Cygwin and MSVC. The current
  MinGW builds look like they are 32-bit.  Approach seems to be to specify a
  custom MSYS / MinGW environment via
  [install.cmd](https://sourceforge.net/p/octave/code/HEAD/tree/trunk/octave-forge/admin/Windows/mingw-w64/dependencies/mingwinstaller/install.cmd)
  scripts to get dependencies.  MSVC builds apparently need MSYS - see [this
  email
  thread](http://octave.1599824.n4.nabble.com/Octave-Visual-Studio-build-td4650732.html).
* BLAS is both of (choice of) OpenBLAS and ATLAS
* MinGW builds use gfortran. It's not clear to me (MB) how the MSVC builds
  deal with Fortran. They may use MinGW gfortran - see links in [this
  thread](http://octave.1599824.n4.nabble.com/Octave-Visual-Studio-build-td4650732.html)

### Sage

See [installing sage from
source](http://doc.sagemath.org/html/en/installation/source.html)

Sage can only be built on Cygwin on Windows.  Uses:

* Cygwin for build chain
* [Blas from ATLAS](https://www.sagemath.org/doc/installation/source.html#system-specific-requirements)
* Fortran from gfortran

### Scilab

See [compiling scilab for
Windows](https://wiki.scilab.org/Compiling%20Scilab%205.x%20under%20Windows)

The instructions include this command to checkout requirements for Windows:

    svn export --force --username anonymous --password Scilab svn://svn.scilab.org/scilab/trunk/Dev-Tools/SE/Prerequirements/Windows scilab

This fetches a large number of Windows binary packages that appear to include
compiled reference BLAS, ATLAS, OpenBLAS, MKL, Python, java.

So:

* MSVC for build chain
* One of reference BLAS, ATLAS, OpenBLAS, MKL
* [Intel Fortran XE
  2011](https://wiki.scilab.org/Visual%20Studio%20C%2B%2B%202008%20Pro%20%26%20Intel%20Fortran%2011)
  or [f2c](https://wiki.scilab.org/Visual%20Studio%20C%2B%2B%202008%20Express)
  for Fortran sources.

### Julia

See [building Julia on Windows](https://github.com/JuliaLang/julia/blob/master/README.windows.md)

Julia uses [MinGW-builds](https://sourceforge.net/projects/mingwbuilds) -
binary builds of dual 32- / 64-bit MinGW compilers.

* MinGW-builds / MSYS2 or MinGW-builds / MSYS for Unix build tools
* OpenBLAS compiled as part of the build process
* Fortran by
  [gfortran](https://github.com/JuliaLang/julia/blob/master/README.md#Required-Build-Tools-External-Libraries)
