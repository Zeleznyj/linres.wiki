Compilation
===========

Download the code with:

::

    git clone --recurse-submodules https://github.com/zeleznyj/linres.git

This also downloads the `json-fortran <https://github.com/jacobwilliams/json-fortran>`__ submodule, which is used to read the input.
If you cloned without ``--recurse-submodules``, run ``git submodule update --init json-fortran``.

The code needs a Fortran compiler with MPI, and BLAS/LAPACK with the Fortran 95 interfaces (blas95, lapack95). The standard build uses the
Intel oneAPI compilers (``ifx`` with the Intel MPI wrapper ``mpiifx``, oneAPI 2025) and the MKL library. Before compiling, set up the oneAPI
environment:

::

    source /opt/intel/oneapi/setvars.sh

There are three ways to compile the code. All of them produce ``linres.x``.

FoBiS
-----

Install `FoBiS.py <https://github.com/szaghi/FoBiS>`__ (python 3):

::

    pip install FoBiS.py

and run, in the directory of the code:

::

    ./build.sh -mode release

``build.sh`` sets the path to MKL in the ``fobos`` file from ``$MKLROOT`` and then calls ``FoBiS.py build``. The json-fortran library is
compiled automatically. Other modes are ``debug`` (runtime checks and traceback), ``fpconsistent`` (``-fp-model consistent``) and
``release-avx2``.

make
----

::

    make            # release (-O3)
    make DEBUG=1    # runtime checks and traceback

json-fortran is again compiled automatically. Do not use parallel make (``-j``): the makefile does not contain the module dependencies.

gfortran
--------

A build with gfortran is also possible (it uses the ``mpif90`` wrapper and MKL):

::

    make -f makefile.gfortran

In this build the k-resolved mode (``"mode": "k_resolved"``) is not available. The gfortran build is mainly used for development and testing.

Unit tests
----------

Unit tests of individual parts of the code (formula kernels, operators, the non-orthogonal model) are in ``tests/unit``. Run them with:

::

    make test                     # or: make -f makefile.gfortran test

The regression tests are described on the `Home page <https://github.com/zeleznyj/linres/wiki>`__.
