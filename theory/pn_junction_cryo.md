# Silicon PN Junction Physics: Room-Temperature to Cryogenic Regime

## 1. Temperature-Dependent Bandgap (Varshni Model)
As temperature $T$ decreases, lattice contraction and reduced electron-phonon interactions widen the silicon bandgap $E_g(T)$:

$$E_g(T) = E_g(0) - \frac{\alpha T^2}{T + \beta}$$

For silicon:
- $E_g(0) = 1.1695\text{ eV}$
- $\alpha = 4.73 \times 10^{-4}\text{ eV/K}$
- $\beta = 636\text{ K}$

At $T = 300\text{ K}$, $E_g \approx 1.12\text{ eV}$. At $T = 4.2\text{ K}$, $E_g \approx 1.17\text{ eV}$.

---

## 2. Intrinsic Carrier Concentration $n_i(T)$
The intrinsic carrier concentration depends exponentially on both $E_g(T)$ and $T$:

$$n_i(T) = \sqrt{N_c(T) N_v(T)} \exp\left(-\frac{E_g(T)}{2 k_B T}\right)$$

where the effective densities of states scale as $T^{3/2}$:
- $N_c(T) = 2.86 \times 10^{19} \left(\frac{T}{300}\right)^{3/2} \text{ cm}^{-3}$
- $N_v(T) = 3.10 \times 10^{19} \left(\frac{T}{300}\right)^{3/2} \text{ cm}^{-3}$

**Cryogenic implication:** At $300\text{ K}$, $n_i \approx 1.0 \times 10^{10}\text{ cm}^{-3}$. Below $100\text{ K}$, $n_i(T)$ collapses by tens of orders of magnitude, causing numerical underflow in standard double-precision float calculations if not handled in log-space.

---

## 3. Built-in Potential ($V_{bi}$) and Depletion Width ($W$)
Under the abrupt junction and full-ionization approximations ($p_p \approx N_A$, $n_n \approx N_D$):

$$V_{bi}(T) = \frac{k_B T}{q} \ln\left(\frac{N_A N_D}{n_i(T)^2}\right)$$

The total depletion width under applied bias $V$ is:

$$W(V, T) = \sqrt{\frac{2 \epsilon_{\text{Si}}}{q} \left(\frac{N_A + N_D}{N_A N_D}\right) (V_{bi}(T) - V)}$$

where $\epsilon_{\text{Si}} = 11.7 \epsilon_0$. As $T$ decreases, $V_{bi}$ increases toward $E_g(T)/q$, which shifts the diode turn-on voltage upward (from $\sim 0.7\text{ V}$ at $300\text{ K}$ to $\sim 1.0\text{–}1.1\text{ V}$ at cryogenic temperatures).

---

## 4. Non-Ideal Shockley Diode Equation
The ideal Shockley equation is extended with the ideality factor $n$ (accounting for recombination in the space-charge region, $1 \le n \le 2$) and parasitic series resistance $R_s$:

$$I = I_s(T) \left[ \exp\left(\frac{q(V - I R_s)}{n k_B T}\right) - 1 \right]$$

where the reverse saturation current $I_s(T)$ scales with $n_i(T)^2$:

$$I_s(T) = q A n_i(T)^2 \left( \frac{D_p}{L_p N_D} + \frac{D_n}{L_n N_A} \right)$$

Because $I$ appears on both sides when $R_s > 0$, this implicit equation must be solved numerically (e.g., via `scipy.optimize.brentq` or the Lambert $W$ function).

---

## 5. Cryogenic Non-Idealities & Model Limitations
Below $\sim 100\text{ K}$, standard room-temperature assumptions begin to break down:
1. **Carrier Freeze-Out (Incomplete Ionization):** Thermal energy $k_B T$ becomes comparable to dopant ionization energies ($\sim 45\text{ meV}$ for boron/phosphorus in Si). Free carrier concentrations $n$ and $p$ drop below $N_D$ and $N_A$, increasing bulk series resistance $R_s$.
2. **Ideality Factor Divergence:** At very low temperatures, $n$ often exceeds $2$ due to tunneling-assisted recombination and trap-assisted transport.
3. **Numerical Stability:** Evaluating $\exp(qV / n k_B T)$ at $4.2\text{ K}$ easily overflows `float64`; log-current formulations or voltage clamping are required in Python simulations.