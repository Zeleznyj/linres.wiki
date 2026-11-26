To compile the code Intel compilers are needed, including the Intel MKL library. 

To download the code, use the command:

::

    git clone --recurse-submodules https://zeleznyj@bitbucket.org/zeleznyj/wannier-linear-response.git 

This ensures that you download json-fortran submodule. 

For compilation install `FoBiS.py <https://github.com/szaghi/FoBiS>`__, which can be done with

::

    pip install FoBiS.py

on most systems. This may require python3.

Make sure that FoBiS.py is in your path and then run:

::

    FoBiS.py build -mode release

in the directory where the code is located (i.e. the wannier-linear-response directory).
