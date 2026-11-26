Tight-binding model
===================

This is a simple tight-binding model which is interfaced to the linear response code. So far it can only do s-d models without spin-orbit coupling, but it could also be expanded.

Filename: model.in
-------------------

Input for the sd_model is given in an .ini like syntax. There are two sections [structure] and [tb]. Within each section order of the keywords is irrelevant. Keywords and values are separated by =. The filename is model.in

[structure]

* dim - number of dimensions of the lattice, can be 1,2 or 3 (1 not tested)
* lattice - the lattice vectors
* lattice_scale - scaling factor for all lattice vectors
* n_atoms - number of atoms
* atoms - list of atoms

[tb] 

* hopping - the value of hopping parameter
* exchange - the exchange parameter
* mag_moms - magnetic moments in the cartesian coordinates
* nns - how many nearest neighors to consider. If this is 2 then we consider nearest and the next nearest neighbor, etc.
* nn_scaling - if nns>1 then this determines how are the hopping parameters for the more distant neighbors scaled. Currently only '2' is supported which means they scale as 1/dist^2

Example:


::

    [structure]
    lattice = 
          1      0        0
        -1/2  sqrt(3)/2   0
          0      0        1
    lattice_scale = 1
    n_atoms = 6
    atoms =  
       0.6610000      0.8220000   0.0
       0.178000       0.339000    0.0
       0.6610000      0.339000    0.0
       0.339000       0.178000    0.5
       0.8220000      0.6610000   0.5
       0.339000       0.6610000   0.5
    dim = 3

    [tb]
    hopping = -1
    nns = 5
    nn_scaling = 2
    exchange = 1.7
    mag_moms = 
         0      2  0 
         1.732 -1  0 
        -1.732 -1  0 
         0      2  0 
         1.732 -1  0  
        -1.732 -1  0 

