# Kubo Formulas

The following response formulas are implemented in the code.

## Linear response

All linear response formulas can be split into two parts, which differ in how they transform under time-reversal (or equivalently under the
reversal of all magnetic moments). Always one is even and the other is odd.

The first part of the Kubo formula corresponds in the small Gamma limit to the Boltzmann formula with constant relaxation time. This formula diverges when Gamma goes to zero. It is called **even** here, since it is even under time-reversal for conductivity. Note, however, that for spin-conductivity, for example, it is actually odd, so this terminology is not so good.

The second part of the Kubo formula corresponds in the zero Gamma limit to the intrinsic contribution. The intrinsic contribution is Gamma independent. It is called **odd** here since it is odd for conductivity.

The following variants of the Kubo formula are implemented. In all the formulas $`\hat{A}`$ is the observable which we are calculating response to, i.e. this could be current operator, spin operator, etc. The response tensor are defined by: $`\delta \mathbf{A} = \chi\mathbf{E}`$.

### Even part of the Kubo formula

**Formula: 1**

The Boltzmann formula with constant relaxation time (constant Gamma here):

$$
\chi_{ij}^{E1} =  -e \frac{\hbar}{2\Gamma} V \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{n} \delta(E_{n\mathbf{k}}-E_F) <n\mathbf{k}|\hat{A}_i|n\mathbf{k}><n\mathbf{k}|\hat{v}_j|n\mathbf{k}>
$$

In the code the delta function is broadened by function:

$$
\delta(x) \sim    \frac{\epsilon}{\pi(\epsilon^2 + x^2)}
$$

where $`\epsilon`$ should be sent to zero.

The epsilon has to be set in the input file when this option is chosen and one should converge this in $`\epsilon`$ that is choose the $`\epsilon`$ small enough so that the result does not change. Keep in mind, however, that small $`\epsilon`$ means you need more k points to converge.

**Formula: 2**

The first part of the Kubo formula in Phys. Rev. B 90, 174423 (2014). This formula goes to the Boltzmann formula for small Gamma, but for finite Gamma it differs.

$$
\chi_{ij}^{E2} = -\frac{e\hbar}{\pi} \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{ n,m} \frac{\Gamma^2 \text{Re}\left(<n\mathbf{k}| \hat{A_i}|m\mathbf{k}> <m\mathbf{k}| \hat{v}_j | n\mathbf{k}>\right)}{[(E_F-\varepsilon_{n\mathbf{k}})^2+\Gamma^2][(E_F-\varepsilon_{m\mathbf{k}})^2+\Gamma^2]}
$$

**Formula: 3**

The Boltzmann formula at finite temperature: the same as formula 1, with the broadened delta function replaced by the derivative of the Fermi-Dirac distribution, $`\delta(E_{n\mathbf{k}}-E_F) \to -\partial f/\partial E\,(E_{n\mathbf{k}})`$, at the temperature given by *temperature* in the input (in K). No $`\epsilon`$ is needed.

### Odd part of the Kubo formula

**Formula: 11**
From Phys. Rev. B 91, 134402 (2015).

$$
\chi_{ij}^{O1} =  2e\hbar \int \frac{d^3\mathbf{k}}{(2\pi)^3}  \sum_{n\ \mathrm{occ}}\ \sum_{m\ \mathrm{unocc}} \text{Im} \left( <{n\mathbf{k}}|\hat{A}_{i} | m\mathbf{k}> <m\mathbf{k} | \hat{v}_j | n\mathbf{k}> \right) \frac{\Gamma^2-(E_{\mathbf{k} n}-E_{\mathbf{k} m})^2}{[(E_{\mathbf{k} n}-E_{\mathbf{k} m})^2+\Gamma^2]^2}
$$

where $`n`$ runs over the occupied states ($`E_{\mathbf{k}n} < E_F`$) and $`m`$ over the unoccupied states ($`E_{\mathbf{k}m} > E_F`$), i.e. the formula is evaluated at zero temperature. For $`\Gamma \to 0`$ it gives the intrinsic (Berry-curvature-like) formula with $`-1/(E_{\mathbf{k}n}-E_{\mathbf{k}m})^2`$.

**Formula: 12**
The second part of the Kubo formula in Phys. Rev. B 90, 174423 (2014). Since it's long it's not written here explicitly, but is obtained from Eq. A8 in Phys. Rev. B 90, 174423 (2014) by replacing $`T_i`$ by $`-A_i`$.

The formulas 11 and 12 both give the intrinsic contribution in the zero $`\Gamma`$ limit, but they otherwise differ. Eq. 12 is probably better justified and so may be more accurate, but is more numerically expensive. Thus if one wants only the intrinsic contribution it is ok to just use Eq. 11 and send Gamma to zero.

## Optical (frequency-dependent) response

These formulas give the interband part of the response to an electric field oscillating with frequency $`\omega`$; the intraband (Drude)
part is not included. The frequencies $`\hbar\omega`$ (in eV) are given by *omegas* in the input, and the result is printed for each of them.
They are most often used with `"calc": "cond"` (optical conductivity and magneto-optics), but they can be used with any quantity. As in formula 11, $`n`$ runs over the occupied states and
$`m`$ over the unoccupied states (zero temperature). We write $`A^i_{nm} = <n\mathbf{k}|\hat{A}_i|m\mathbf{k}>`$, $`v^j_{nm} = <n\mathbf{k}|\hat{v}_j|m\mathbf{k}>`$ and $`\Delta_{nm} = E_{\mathbf{k}n} - E_{\mathbf{k}m}`$.

**Formula: 101**

Real part, absorptive (resonant) term only:

$$
\chi_{ij}^{101}(\omega) = -e\hbar \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{n\ \mathrm{occ}}\ \sum_{m\ \mathrm{unocc}} \text{Re}\left(A^i_{nm} v^j_{mn}\right) \frac{\Gamma}{\hbar\omega\left[(\hbar\omega - (E_{\mathbf{k}m}-E_{\mathbf{k}n}))^2 + \Gamma^2\right]}
$$

**Formula: 102**

Imaginary part, absorptive (resonant) term only. The same as 101 with $`\text{Re}`$ replaced by $`\text{Im}`$. For the conductivity, $`\text{Im}(v^i_{nm} v^j_{mn})`$ is antisymmetric in $`i,j`$, so this gives the antisymmetric (Hall) part, which is relevant for magneto-optics (e.g. the Kerr effect):

$$
\chi_{ij}^{102}(\omega) = -e\hbar \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{n\ \mathrm{occ}}\ \sum_{m\ \mathrm{unocc}} \text{Im}\left(A^i_{nm} v^j_{mn}\right) \frac{\Gamma}{\hbar\omega\left[(\hbar\omega - (E_{\mathbf{k}m}-E_{\mathbf{k}n}))^2 + \Gamma^2\right]}
$$

**Formulas: 103 and 104**

More complete versions of 101 and 102, which include both the resonant and the anti-resonant terms and both the absorptive and the
dispersive parts. They are more expensive, but more precise at low energies and for finite $`\Gamma`$. With

$$
K_{ij} = \int \frac{d^3\mathbf{k}}{(2\pi)^3} \sum_{n\ \mathrm{occ}}\ \sum_{m\ \mathrm{unocc}} \frac{\Delta_{nm}}{\Delta_{nm}^2+\Gamma^2} \left[\frac{v^j_{nm}A^i_{mn}}{\hbar\omega - \Delta_{nm} + i\Gamma} + \frac{A^i_{nm}v^j_{mn}}{\hbar\omega + \Delta_{nm} + i\Gamma}\right]
$$

the formulas are

$$
\chi_{ij}^{103}(\omega) = -e\hbar\, \text{Im}\, K_{ij}, \qquad \chi_{ij}^{104}(\omega) = e\hbar\, \text{Re}\, K_{ij}.
$$

Near the resonance $`\hbar\omega \approx E_{\mathbf{k}m}-E_{\mathbf{k}n}`$ and for small $`\Gamma`$, the second term dominates and $`\Delta_{nm}/(\Delta_{nm}^2+\Gamma^2) \approx -1/\hbar\omega`$; formulas 103 and 104 then reduce to 101 and 102. Degenerate pairs of states ($`\Delta_{nm} \approx 0`$, see *zero_cutoff*) are skipped.

For the conductivity the result is in units of 1/(Ohm cm), as for the other formulas.

## Second-order response

**Formula: 21**
Second-order Boltzmann for conductivity. Not finished.
