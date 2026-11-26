Development version of the code
================================

A new version of the code is available at a Devel branch. This has completely different input format and is not fully tested yet.

Installation
-------------

You will need fortran compilers to compile the code. Tested with Intel fortran compilers, but gfortran should work as well.

Download the development version of the program by

::

    git clone https://bitbucket.org/zeleznyj/wannier-linear-response.git -b devel

The program uses a json-fortran library for parsing the input file. Download `json-fortran <https://github.com/jacobwilliams/json-fortran>`__ and compile it first. Set the location of the json-fortran library in the makefile. Then use make to compile:

::

    make

How to use the code
--------------------
See `here <https://bitbucket.org/zeleznyj/wannier-linear-response/wiki/Compilation>`__ for description on how to compile the code.

See `here <https://bitbucket.org/zeleznyj/wannier-linear-response/wiki/Input>`__ for a description of the new input format.

See `here <https://bitbucket.org/zeleznyj/wannier-linear-response/wiki/Kubo_devel>`__ for a description of the Kubo formulas.

Run the code with 
::

    linres.x -i input.json > output

where input.json is the input file and output is a file where output will be printed.