# Simple Energy System Model of Finland (SpineOpt)

This repository contains a simplified energy system model of Finland developed using **SpineOpt** and **Spine Toolbox** as part of a university course project. The model represents the Finnish electricity system for the year 2019 and is used to analyze system operation, costs, emissions, and generation mix.


## Overview

The model is based on a single-node representation of Finland’s electricity system. It includes electricity demand, generation technologies, fuel prices, CO₂ emissions, renewable energy availability, and electricity trade.

The main purpose of this project is to:
- Build a working energy system model using SpineOpt
- Analyze simulation outputs and system behavior
- Compare modeled results with historical data (ENTSO-E)
- Understand limitations and assumptions of energy system modeling
- Explore possible system extensions through scenario design


## Model Description

The model includes:

- Hourly electricity demand (MWh/h)
- Generation capacities (MW)
- Renewable energy capacity factors (0–1)
- Fuel and CO₂ prices (€ / MWh, € / ton CO₂)
- CO₂ emission intensities (ton CO₂ / MWh)
- Electricity imports and exports

The system is solved using SpineOpt optimization framework.

## Tools and Technologies

- SpineOpt
- Spine Toolbox
- Python (environment support via Spine Toolbox)
- Excel (result analysis and visualization)
- SQLite databases

## Repository Structure


input.sqlite                # Input database for SpineOpt model
results.sqlite              # Output results from model simulation
analysis_results.xlsx       # Processed results and visualizations
model_extension_scenario.pdf # Scenario planning and system extension discussion


## Key Analyses Performed

### 1. Cost Analysis
- Calculation of generation cost per technology
- Marginal electricity price analysis (node_price_t)
- Identification of marginal price-setting technologies

### 2. Generation Mix
- Annual electricity production by source
- Import/export contribution analysis
- Comparison with ENTSO-E historical generation data (2019)

### 3. System Comparison
- Modeled vs historical electricity prices
- Differences between simulated and real system behavior
- Discussion of modeling assumptions and limitations

## Scenario Planning

A system extension scenario was designed to explore potential future changes in the Finnish energy system. The scenario includes:

- Selection of a priority energy system objective
- Identification of key system changes
- Estimation of system impacts
- Discussion of implementation challenges
- Data requirements and modeling limitations


## Key Learnings

- Energy system models require careful assumptions and simplifications
- Marginal prices are strongly influenced by marginal generation units
- Renewable integration significantly impacts system operation
- Model validation requires comparison with real-world datasets
- Scenario design is essential for understanding future system evolution


## Author
Syeda Sakina Haider
Course Project – Energy System Modeling (SpineOpt)

---
