# Difference-in-Differences with Multiple Time Periods

**Master's Thesis in Economics – University of Bonn (2025)**

## Project Overview

This research investigates the reliability of Difference-in-Differences (DiD) estimators in causal inference settings with staggered treatment adoption, heterogeneous treatment effects, and dynamic treatment effects.

Using a Monte Carlo simulation framework, the study examines the limitations of conventional Two-Way Fixed Effects (TWFE) regression and evaluates the performance of modern econometric estimators designed to address these limitations.

## Methodology

The research examines four major econometric frameworks:

- **Two-Way Fixed Effects (TWFE):** Conventional panel data regression.
- **Goodman-Bacon (2021):** Decomposition of TWFE estimates to understand weighting problems and sources of estimation bias.
- **Callaway & Sant'Anna (2021):** Estimation and aggregation of group-time average treatment effects.
- **Sun & Abraham (2021):** Interaction-weighted event-study estimation under heterogeneous treatment effects.

## Simulation Framework

A Monte Carlo simulation framework was developed to evaluate estimator performance under controlled experimental conditions.

- 6 distinct data-generating processes (DGPs)
- 600 observational units across 30 states
- 36 time periods (1990–2025)
- 21,600 panel observations per simulated dataset
- 500 Monte Carlo replications per DGP
- State-level clustered standard errors

The simulation scenarios progressively introduce different treatment adoption patterns and treatment effect structures.

| Scenario | Treatment Adoption | Treatment Effects |
|---|---|---|
| DGP 1 | Simultaneous | Constant |
| DGP 2 | Simultaneous | Dynamic |
| DGP 3 | Staggered | Homogeneous and constant |
| DGP 4 | Staggered | Heterogeneous and constant |
| DGP 5 | Staggered | Homogeneous and dynamic |
| DGP 6 | Staggered | Heterogeneous and dynamic |

## Key Findings

- Conventional TWFE performs reliably under simultaneous treatment adoption or staggered adoption with homogeneous, constant treatment effects.
- Under staggered adoption with heterogeneous or dynamic treatment effects, TWFE can produce systematically biased estimates.
- In the most challenging simulation scenario, TWFE produces statistically significant negative estimates despite positive underlying treatment effects in expectation.
- Both Callaway–Sant'Anna and Sun–Abraham successfully recover dynamic treatment effect paths close to the simulated truth.
- Modern estimators improve the credibility of causal inference, although this may involve a trade-off in statistical precision.

## Technical Skills Demonstrated

- Causal inference and impact evaluation
- Monte Carlo simulation
- Statistical modelling
- Panel data analysis
- Econometric modelling
- Fixed effects regression
- Event-study analysis
- Synthetic data generation
- Estimator benchmarking and validation
- Statistical inference and uncertainty quantification
- Data visualization
- Quantitative research

## Practical Applications

The methodological framework is relevant to a wide range of analytical problems, including:

- Business intervention and campaign effectiveness
- Product launches and staggered feature rollouts
- Financial and regulatory impact assessment
- Economic policy evaluation
- Observational studies and quasi-experimental designs

## Conclusion

The results demonstrate the importance of selecting appropriate statistical estimators when evaluating causal relationships in complex longitudinal datasets. Conventional regression methods may produce misleading conclusions when treatment timing and treatment effects vary across groups.

Modern causal inference methods provide more reliable alternatives for data-driven decision-making.

## Author

**Duc Thinh Phung**

M.Sc. Economics – University of Bonn

Specialization: Data Analytics
