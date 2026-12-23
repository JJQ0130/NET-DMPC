# NET-DMPC

This repository provides the simulation data supporting the following paper:

**Hierarchical Control of Electric Commercial Vehicle Platoons on Graded Roads via Net Additional Energy Optimization**

## Dataset Overview

The dataset contains simulation results for the hierarchical control of electric commercial vehicle platoons on graded roads, including energy consumption, vehicle trajectories, car-following performance, and computational efficiency.

## Directory Structure

| Directory | Description |
|---|---|
| `01_weight_sensitivity` | Sensitivity analysis of five objective-function weight combinations. |
| `02_random_seed_validation` | Ten randomized scenarios comparing the proposed method with IDM, PECC, CLAC, and ADCS, including representative road-segment results. |
| `03_ablation` | Ablation experiments, comparisons of alternative energy objectives, and solver performance results. |
| `04_string_stability` | Platoon responses to positive and negative leader speed disturbances. |
| `05_fleet_scale` | Scalability experiments with 5, 7, and 9 follower vehicles. |

## File Descriptions

- `*timeseries.csv`: Time-series simulation data.
- `*summary.csv`: Summary statistics of individual experiments.
- `*validation.csv`: Aggregated experimental performance metrics.
- `result.csv`: Results of alternative energy objective experiments.
- `solver_formulation_trials.csv`: Computational performance of QP and SLSQP.

## Data Format

All data files are provided in CSV format. Variable names and corresponding units are indicated in the column headers.
