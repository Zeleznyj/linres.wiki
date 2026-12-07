# Rashba model

This is a simple model, which contains parabolic bands with exchange coupling to magnetic moment and Rashba and Dresselhaus spin-orbit coupling. 

The Hamiltonian is given by:

$$
H(\mathbf{k}) = t \mathbf{k}^2 -J_{sd} \mathbf{M}\cdot{\mathbf{\sigma}} + \alpha_R(k_x\sigma_y - k_y\sigma_x) + \alpha_D(k_y\sigma_y-k_x\sigma_x),
$$

where $`t`$ is the hopping parameter, $`J_{sd}`$ is the exchange interaction parameter, $`\mathbf{M}`$ is the magnetization,
$`\sigma`$ is the vector of Pauli matrices, $`\alpha_R`$ is the Rashba parameter and $`\alpha_D`$ is the Dresselhaus parameter.

This model is normally used as two-dimensional and would typically simulate an interface. It is defined, however, also for a 3d case, which can also make sense as the Rashba or Dresselhaus terms can also exist in the bulk. If you use it as a 2D code you simply have to specify only one k-point in the z direction. However, keep in mind that the 2D mode is not implemented in the code, which means the units of the output will be wrong in such a case! 

To use this model, specify "Rashba" as the model_type and the model parameters in model.Rashba section. You also need to specify the lattice
vectors. Note that the lattice vectors only matter here in that they define the Brillouin zone over which the k-space integration is done. Here's an example:

```
"model": {
"model_type": "Rashba",
"lattice_vectors": [[1,0,0],[0,1,0],[0,0,1]],
"Rashba": {
  "t": 1,
  "J_sd": 1,
  "M": [1,0,0],
  "a_R": 0.1,
  "a_D": 0.1
  }
 }
```


By default, the k-points are shifted by $`-(\mathbf{b}_1+\mathbf{b}_2)/2`$, where $`\mathbf{b}_i`$ are the reciprocal lattice vectors, so that the k-point grid is centred at $`\mathbf{k}=0`$ (the model is not periodic in k-space). This can be switched off with `"shift_k": false` in the model.Rashba section.
