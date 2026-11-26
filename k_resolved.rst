k_resolved mode
================

The k-resolved mode outputs the result on a mesh of k-points instead of the integrated result. So far, it's possible to use a 2d grid
(plane) or a 3d grid spanning the unit cell in reciprocal space. The input is described `here <https://bitbucket.org/zeleznyj/wannier-linear-response/wiki/Input>`__.

The result is written using the stream unformatted output. This format is not human readable!. You can load the result into python using the
numpy fromfile function and then reshape using the reshape function to the correct shape.

In the output file, the output array is stored as X[k1,k2,k3,x,p], where k1,k2,k3 label the kpoints (in the 2d mode there is only k1 and k2
), x groups together all the indices of the response tensor (so would run from 1 to 9 for a 3x3 tensor) and p groups together all
the calculation parameters (gamma,Fermi level, formula...). You can see in the file 'k_resolved.spec' how the parameter number corresponds to the individual parameters. The X array is stored in the output file in the C order, not the Fortran order! This means that the first parameter iterates the fastest and the last the slowest. The indices of the response tensor are grouped to the variable x using the Fortran order though. 

The .spec file also contains information about the shape of the tensor, which is useful for reading as the .out file has no information about the shape: it simply contains a sequence of floats.

The stream output format is very common and the C ordering is the standard one in most languages so reading the output should be quite simple. In python, for a 3d mode for a 3x3 tensor:

::

    X = np.fromfile('k_resolved.out')
    Xr1 = X.reshape([nk1,nk2,nk3,n_x,n_p])
    Xr2 = Xr1.reshape([nk1,nk2,n3,3,3,n_p],order='F')

Here, nk1,... refers to number of kpoints, n_x to number of x values and n_p to number of parameter combinations.

It is also possible to easily read the result into fortran by using the :code:`access='stream'` parameter when opening the file. You have to use the reshape, properly to respect the ordering of the array.

This is implemented in the analyze_res.read_k_resolved functions, which can be used simply as:

::
    
    X = read_k_resolved('k_resolved.out')

This returns xarray object. The first two or three indeces of this array (depending on the dimension of the k-grid) correspond to the
k-points, the indeces after that are the indeces of the response tensor itself (for, exampe i,j for sigma_ij) and the last index labels the
parameters. 


.. note::

    The 3d mode is now parallelized over k-points, similarly to the way the response is parallelized. The 2d mode is not parallelized yet.

Units
~~~~~~

This has the same units as the response, or more precisely has the units of the k-space density of the total response. This means that when you sum up over the k-points and multiply by the volume of the k-space unit cell, you get the same number as what the response mode returns.
