# Ising Model for Depression

This repository contains an R script and simulated data for fitting and simulating an Ising model of depressive symptoms. The script estimates an Ising model, visualizes the network, and runs time-series simulations under different connectivity and stress conditions.

## Contents
- `SimcodeHysteresis_CramerEtAl_SimulatedData - Denny Borsboom.R`: R script that fits the Ising model, plots the network, and runs simulations.
- `Simdata - Denny Borsboom.txt`: Simulated binary symptom data (rows = time points/observations, columns = symptoms).
- `crameretal2016.pdf`: Reference paper included for context.

## Requirements
- R
- R packages: `IsingFit`, `qgraph`

## Usage
1. The script reads `Simdata.txt`:

```r
read.table("Simdata.txt", header = FALSE) -> data
```

2. Run the script in R:

```r
source("SimcodeHysteresis_CramerEtAl_SimulatedData - Denny Borsboom.R")
```

3. Output files are written as PDFs (network plot and simulation results) in the working directory.

## Notes
- The script defines 14 symptom variables and uses the fitted Ising model parameters for simulations.
- The simulated data are included because the original data are not open (as noted in the script comments).
