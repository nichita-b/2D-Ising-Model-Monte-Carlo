# Finding a phase transition in the Ising model with Monte Carlo simulation

The **Ising model** represents a magnet as a grid of spins, each pointing up or down. Neighbouring spins favour alignment. At low temperature, most spins point the same way. As the lattice heats up, patches of opposing spins appear. Near the transition, rearranging those patches produces large fluctuations in energy. Analyzing this system can be done with a Monte-Carlo simulation.

On a $50\times50$ lattice, I ran **four independent Monte Carlo chains at each of 21 temperatures**. The highest sampled heat capacity was **2.12 ± 0.21** in units of $k_B$ per spin, at **227 K**. Onsager’s infinite-lattice prediction is **226.92 K** for this coupling. The peak falls near the prediction, with its location resolved only at the 15 K spacing of the scan.

![A 50 × 50 lattice starts with every spin up. As the temperature rises, opposite spins form domains and the absolute magnetization falls.](figures/ising-order-to-disorder.gif)

*The animation follows one lattice as it heats from 127 to 347 K. The dot shows its instantaneous absolute magnetization. The estimates below come from separate runs held at fixed temperatures.*

## What changes near the transition?

I measured three quantities. **Energy per spin** tracks how often neighbours agree. **Heat capacity** measures how strongly mean energy responds to heating. **Absolute magnetization** measures alignment across the whole lattice. Taking the absolute value gives equal weight to an ordered lattice pointing up and one pointing down.

![Mean energy rises with temperature, heat capacity peaks at 227 K, and absolute magnetization falls. The dashed line marks Onsager’s critical temperature.](figures/temperature-scan.png)

| Temperature | Energy per spin, $E/(N k_B)$ [K] | Heat capacity per spin, $C_V/(N k_B)$ | Mean absolute magnetization |
| :--- | :--- | :--- | :--- |
| 167 K | −190.79 ± 0.05 | 0.313 ± 0.006 | 0.9732 ± 0.0002 |
| **227 K** | −141.7 ± 0.7 | 2.12 ± 0.21 | 0.590 ± 0.034 |
| 347 K | −66.82 ± 0.04 | 0.255 ± 0.002 | 0.0405 ± 0.0006 |

Each entry is the mean of four chain estimates ± one Monte Carlo standard error. **The peak is also the least precisely estimated of these three heat capacities.** At 227 K the standard error is about 10% of the estimate, compared with about 2% at 167 K and less than 1% at 347 K.

At 347 K the mean absolute magnetization is only 0.0405, yet neighbouring spins still point the same way about **67% of the time**. This follows from the energy. Each aligned bond contributes $-J$, each opposing bond contributes $+J$, and there are two bonds per spin. Local alignment can persist even when opposite domains largely cancel across the lattice.


## How does the Monte Carlo sampler work?

There are $2^{2500}$ possible spin configurations. I sample from their equilibrium distribution using **single-spin Metropolis updates**. With periodic boundaries and zero external field, the energy is $E=-J\sum_{\langle ij\rangle}s_i s_j$, counting each neighbouring pair once. Here $s_i=\pm1$ and $J/k_B=100$ K.

1. Pick one site uniformly at random. Flipping it changes only four bonds, so the energy difference is $\Delta E=2Js_i\sum_{j\in\mathrm{nn}(i)}s_j$.
2. Accept the flip with probability $\min(1,e^{-\Delta E/(k_BT)})$. Energy-lowering flips always succeed. After a rejection the chain stays in its current state.
3. Repeat for one **sweep** of $N=2500$ proposals, then record energy and magnetization. The forward and reverse proposals are equally likely, so the acceptance rule satisfies detailed balance with the Boltzmann distribution. Its unknown normalization cancels in the probability ratio.

At each temperature I discarded 1,000 warm-up sweeps and measured the next 3,000 in each run. I estimated heat capacity from the energy variance within each run,

$$
\frac{C_V}{N k_B}=\frac{\langle E^2\rangle-\langle E\rangle^2}{N(k_BT)^2}.
$$

Successive sweeps are correlated. I therefore calculated one estimate per chain and used the spread of the four estimates to quantify uncertainty in their mean, $\mathrm{SE}=s_{\mathrm{chains}}/\sqrt{4}$. This captures run-to-run variation. Shared bias from incomplete equilibration requires a separate check.

## How are the results checked?

**Starting conditions mattered.** At 152 K, a randomly initialized chain retained opposing domains throughout the run. Its energy stayed above that of an aligned-start chain even after burn-in. Below the transition I therefore used two all-up and two all-down starts. Both orientations are equivalent for the three observables. At and above the exact transition temperature I used two aligned and two random starts.

![Energy and absolute magnetization over 4,000 sweeps. At 152 K the two starts stay separated. At 227 K their energies overlap while magnetization continues to fluctuate.](figures/starting-conditions.png)

**A small lattice gives an exact benchmark.** At 275 K I enumerated all 512 states of a $3\times3$ lattice, weighted each by its Boltzmann probability, and compared the result with 40,000 measured Monte Carlo sweeps.

| Observable | Exact | Monte Carlo |
| --- | --- | --- |
| Energy per spin [K] | −130.196 | −129.751 |
| Heat capacity per spin [units of $k_B$] | 0.620 | 0.617 |
| Mean absolute magnetization | 0.757 | 0.756 |

## Conclusions

The heat-capacity peak at **227 K** coincides with the loss of alignment across the lattice. Local order persists well above the transition. Even at 347 K, about two-thirds of neighbouring spins still point the same way. The four independent runs put the relative standard error on the peak height at about **10%**. To locate the transition more precisely, I would sample temperatures more finely around 227 K and compare how the peak shifts with lattice size.

## Disclaimer

Project was done during my time at the University of Groningen in 2025 without the use of generative AI.
