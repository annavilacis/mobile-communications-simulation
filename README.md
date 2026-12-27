# Mobile Communications — Cellular Uplink Simulation

Monte Carlo simulation of uplink communications in a cellular network, developed as a collaborative final project for the Mobile Communications course (2026–2027) at Universitat Pompeu Fabra.

The project explores how frequency reuse, fractional power control and propagation conditions affect the signal-to-interference ratio (SIR) and achievable user throughput in an interference-limited wireless network.

## Simulation scenario

| Parameter | Value |
| --- | --- |
| Cellular layout | 19 hexagonal cells (central cell and two rings) |
| Sectorization | 3 sectors per cell, 120° each |
| Active users | One user per sector on the modeled channel |
| Monte Carlo snapshots | 20,000 |
| SIR samples per curve | 60,000 (three central sectors) |
| Channel model | Distance-dependent path loss and independent log-normal shadowing |
| Shadowing standard deviation | 8 dB |
| Path loss exponents | 3, 3.8 and 4.5 |
| Frequency reuse factors | 1, 3 and 9 |
| SIR target | −5 dB for at least 97% of users |
| Total bandwidth for throughput analysis | 100 MHz |
| Random seed | 2026 |

Thermal noise and multipath fading are neglected in this model. Statistics are collected in the central cell to reduce edge effects.

## Analysis

1. **Frequency reuse:** comparison of SIR distributions for reuse factors 1, 3 and 9 without power control.
2. **Fractional power control:** sweep of power control exponents from 0 to 1 in increments of 0.01 to maximize the fraction of users meeting the SIR target.
3. **Propagation sensitivity:** analysis of the effect of different path loss exponents on interference and optimized power control.
4. **Achievable throughput:** comparison of average and 3rd-percentile user rates, accounting for bandwidth per sector and a 4 dB gap to capacity.

## Selected simulation results

### Frequency reuse without power control

For a path loss exponent of 3.8:

| Reuse factor | Users meeting SIR ≥ −5 dB | Mean throughput | Throughput attained by 97% of users |
| --- | ---: | ---: | ---: |
| 1 | 75.37% | 179.9 Mbps | 1.04 Mbps |
| 3 | 95.03% | 129.2 Mbps | 3.27 Mbps |
| 9 | 98.94% | 66.9 Mbps | 4.80 Mbps |

Higher frequency reuse factors improve interference-limited coverage at the expense of bandwidth per sector.

### Fractional power control (reuse factor 3)

| Path loss exponent | Optimal power control exponent | Users meeting SIR ≥ −5 dB |
| --- | ---: | ---: |
| 3.0 | 0.50 | 94.90% |
| 3.8 | 0.55 | 98.70% |
| 4.5 | 0.55 | 99.59% |

For the reference path loss exponent of 3.8, fractional power control with reuse factor 3 increases the SIR target attainment from 95.03% to 98.70% in the simulated scenario.

These results are the saved outputs of the original project.

## Repository structure

```text
mobile-communications-simulation/
├── notebooks/
│   └── cellular-uplink-simulation.ipynb
├── docs/
│   └── final-report.docx
└── README.md
```

- [Simulation notebook](notebooks/cellular-uplink-simulation.ipynb): geometry, channel model, Monte Carlo implementation, analysis, plots and original saved results.
- [Final report](docs/final-report.docx): description of simulation functions and discussion of the four experiments.

## Technologies and execution

Python 3, NumPy, Matplotlib, and Jupyter Notebook / Google Colab.

To run locally, install the dependencies:

```bash
python -m pip install numpy matplotlib notebook
jupyter notebook
```

Open `notebooks/cellular-uplink-simulation.ipynb` and run the cells in order. The notebook may also be opened in Google Colab.

## Academic context

This repository presents original collaborative coursework. The notebook and report are preserved unchanged, including saved plots, outputs and document formatting. The simulation assesses a simplified cellular uplink model rather than a deployed commercial mobile network. Results are reported from the submitted work; the notebook has not been independently rerun for this portfolio.
