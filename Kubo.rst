Kubo Formulas
==============

The following response formulas are implemented in the code.

Linear response
----------------

All linear response formulas can be split into two parts, which differ in how they transform under time-reversal (or equivalently under the
reversal of all magnetic moments). Always one is even and the other is odd.

The first part of the Kubo formula corresponds in the small Gamma limit to the Boltzmann formula with constant relaxation time. This formula diverges when Gamma goes to zero. It is called **even** here, since it is even under time-reversal for conductivity. Note, however, that for spin-conductivity, for example, it is actually odd, so this terminology is not so good.

The second part of the Kubo formula corresponds in the zero Gamma limit to the intrinsic contribution. The intrinsic contribution is Gamma independent. It is called **odd** here since it is odd for conductivity.

The following variants of the Kubo formula are implemented. In all the formulas :math:`\hat{A}` is the observable which we are calculating response to, i.e. this could be current operator, spin operator, etc. The response tensor are defined by: :math:`\delta \mathbf{A} = \chi\mathbf{E}`.

Even part of the Kubo formula
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Formula: 1**

The Boltzmann formula with constant relaxation time (constant Gamma here):

.. math::

    \chi_{ij}^{E1} =  -e \frac{\hbar}{2\Gamma} V \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{n} \delta(E_{n\mathbf{k}}-E_F) <n\mathbf{k}|\hat{A}_i|n\mathbf{k}><n\mathbf{k}|\hat{v}_j|n\mathbf{k}>

In the code the delta function is broadened by function:

.. math::
        
    \delta(x) \sim    \frac{\epsilon}{\pi(\epsilon^2 + x^2)}

where :math:`\epsilon` should be sent to zero.

The epsilon has to be set in the input file when this option is chosen and one should converge this in :math:`\epsilon` that is choose the :math:`\epsilon` small enough so that the result does not change. Keep in mind, however, that small :math:`\epsilon` means you need more k points to converge.

**Formula: 2**

The first part of the Kubo formula in Phys. Rev. B 90, 174423 (2014). This formula goes to the Boltzmann formula for small Gamma, but for finite Gamma it differs.

.. math::

    \chi_{ij}^{E2} = -\frac{e\hbar}{\pi} \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{ n,m} \frac{\Gamma^2 \text{Re}\left(<n\mathbf{k}| \hat{A_i}|m\mathbf{k}> <m\mathbf{k}| \hat{v}_j | n\mathbf{k}>\right)}{[(E_F-\varepsilon_{n\mathbf{k}})^2+\Gamma^2][(E_F-\varepsilon_{m\mathbf{k}})^2+\Gamma^2]}

Odd part of the Kubo formula
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Formula: 11**
From Phys. Rev. B 91, 134402 (2015).

   .. math::

    \chi_{ij}^{O1} =  2e\hbar \int \frac{d^3\mathbf{k}}{(2\pi)^3}  \sum_{n\neq m} \text{Re} \left( <{n\mathbf{k}}|\hat{A}_{i} | m\mathbf{k}> <m\mathbf{k} | \hat{v}_j | n\mathbf{k}> \right) \frac{\Gamma(E_{\mathbf{k} n}-E_{\mathbf{k} m})}{[(E_{\mathbf{k} n}-E_{\mathbf{k} m})^2+\Gamma^2]^2}\big(f(E_{\mathbf{k} n})-f(E_{\mathbf{k} m}\big)

**Formula: 12**
The second part of the Kubo formula in Phys. Rev. B 90, 174423 (2014). Since it's long it's not written here explicitly, but is obtained from Eq. A8 in Phys. Rev. B 90, 174423 (2014) by replacing :math:`T_i` by :math:`-A_i`.

The formulas 1 and 2 both give the intrinsic contribution in the zero :math:`\Gamma` limit, but they otherwise differ. Eq. 2 is probably better justified and so may be more accurate, but is more numerically expensive. Thus if one wants only the intrinsic contribution it is ok to just use Eq. 1 and sent Gamma to zero.

Second-order response
----------------------

**Formula: 21**
Second-order Boltzmann for conductivity. Not finished.
