# Statistical Mechanics

Computational coursework from *Física Teórica 3* (Theoretical Physics 3, Statistical Mechanics), Facultad de Ciencias
Exactas y Naturales, Universidad de Buenos Aires (FCEN–UBA), second semester of 2025.

The subject is the two-dimensional Ising model on the square and honeycomb lattices, simulated with the Metropolis
algorithm. The repository contains the class notebook in which the method is developed and tested, and the homework
report that applies it to lattices of linear size up to *L* = 100, with the simulation data. The simulations are checked against
exact enumeration of small lattices and against the exact specific heat of finite lattices.

Authors: Thiago Corte and Lautaro Mansi.

## Contents

| Notebook | Contents |
|---|---|
| [Homework: Ising model on the square and honeycomb lattices](Homework/ising_model_report.ipynb) | Thermalization and correlation times; magnetization, energy, susceptibility and specific heat for sizes between *L* = 10 and 100; finite-size scaling of the susceptibility peak; comparison with exact specific heats |
| [Class work: the Metropolis algorithm step by step](Class-Work/ising_model_guide.ipynb) | Construction and tests of the Metropolis functions; approach to equilibrium; convergence of averages and autocorrelation; phase transition; critical temperature; representation of the honeycomb lattice in a rectangular array |

## Main results

The critical temperatures come from the maximum of the susceptibility, extrapolated linearly in 1/*L* to the infinite
lattice (homework, Section 8). Units are *J* = *k*<sub>B</sub> = 1 and the uncertainties are statistical.

| Lattice | *T*<sub>c</sub>, simulation | *T*<sub>c</sub>, exact |
|---|---|---|
| Square | 2.2680 ± 0.0008 | 2/ln(1 + √2) = 2.2692 |
| Honeycomb | 1.5179 ± 0.0010 | 2/ln(2 + √3) = 1.5187 |

- The height of the susceptibility maximum grows approximately as *L*<sup>7/4</sup> on both lattices.
- The specific heat agrees with the exact finite-lattice result for every size at which it was recorded, with rms
  deviations between 0.4 % and 3.3 %.
- The window used to fit each maximum has to shrink with the width of the peak. A window of fixed width gives critical
  temperatures that are too high by 0.006 (square) and 0.005 (honeycomb).

![Extrapolation of the temperature of the susceptibility maximum to the infinite lattice](Homework/figures/critical_temperature.png)

## Data

`Homework/data` contains one CSV file per simulation run, `<lattice>/L<size>_run<number>.csv`.

| Column | Meaning |
|---|---|
| `T` | temperature |
| `m_abs` | mean absolute magnetization per spin |
| `e` | mean energy per spin |
| `chi` | susceptibility per spin, from the variance of the absolute magnetization |
| `c` | specific heat per spin, from the variance of the energy |
| `n_equil`, `n_avg` | Monte Carlo steps used to thermalize and to average, when recorded with the data |

Some runs contain only `chi`. In the honeycomb runs L030_run1, L040_run1, L050_run1, L060_run1 and L080_run1 each bond
was counted twice, so `e` has to be divided by 2 and `c` by 4; the report does this when it loads them.
`exact_specific_heat` contains tables of the exact specific heat of finite lattices.

## Running the notebooks

The notebooks were run with Python 3.13 and the package versions in [requirements.txt](requirements.txt).

```
pip install -r requirements.txt
jupyter lab
```

Run each notebook from its own folder, because the data are read by relative path. The homework takes about
6 minutes and the class notebook a little over an hour on one core.

## Credits

The exercise statements and the tables of exact specific heats are course material by the teaching staff of Física
Teórica 3. The literature is cited in each notebook.
