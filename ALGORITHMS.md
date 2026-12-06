# Algorithms used in LANTERN

LANTERN uses **no machine-learning algorithms**. No model is trained on data to make predictions. The analysis combines rule-based steps, linear optimisation and classical statistical estimation and inference. Each step is traceable to a stated rule, objective or estimator, recorded in [`ADR.md`](../ADR.md).

## Summary

| Type | Used for | Main code |
| --- | --- | --- |
| Rule-based classification and allocation | Housing stock, urban inclusion, deployable headroom and its equal-sharing alternative, flats, hot water, sequencing rules S0–S4 and S0r, rollout scenarios Ra–Rd, dense-and-late zones | `stock.py`, `network.py`, `demand.py`, `sequencing.py`, `rollout.py` |
| Linear programming | Optimised schedules O1, O2, O4 and O5, with and without whole-house retrofit | `sequencing.py` |
| Statistical estimation | Energy signatures, gas calibration, coincidence decay curve | `demand.py`, `calibration.py`, `capacity.py` |
| Simulation | Random sampling for coincidence, Monte Carlo homes within headroom | `capacity.py` |
| Distributional and spatial statistics | Concentration index and its Erreygers correction, global, local and bivariate Moran's I, within-primary permutations, inequality of headroom, correlation checks with bootstrap intervals | `equity.py`, `spatial_stats.py`, notebook `08_spatial` |
| Sensitivity analysis | Morris elementary-effects screening | `screening.py` |
| Counterfactual decomposition | Network, allocation and interaction components | notebook `08_spatial` |

## 1. Rule-based steps

| Step | Rule | ADR | Code |
| --- | --- | --- | --- |
| Archetype classification | Each home is assigned to one of 14 house archetypes or flats from built form, age band and floor area. Verisk gross area is first rescaled to EPC floor area using the median ratio of UPRN-matched houses in each built-form group. Unspecified terraces take their end or mid position from EPC shares; EPC fills homes missing from Verisk. | ADR-010 to ADR-012 | `stock.classify_verisk`, `stock.classify_epc`, `stock.area_calibration`, `stock.split_terraces` |
| Urban inclusion | A primary is included when at least 50% of its Census 2021 households are in urban output areas. | ADR-013 | `areas.py` |
| Primary-level headroom | Firm capacity minus maximum demand and accepted connections; planned works add no capacity. | ADR-015, ADR-017 | `network.py` |
| Deployable headroom | Each upstream substation's published headroom is shared among the substations it feeds, in proportion to their own positive headroom; a primary's deployable headroom is the lower of its own headroom and its shares. Missing upstream data are imputed with the operator's mean ratio. | ADR-016 | `network.share_limit`, `network.deployable` |
| Equal upstream sharing (sensitivity) | Each upstream substation's headroom is shared equally (max–min) among the substations it feeds, each up to its own headroom; what one cannot use passes to the others. | ADR-050 | notebook `08_spatial` |
| Flats | Flats take the mid-terrace (T-RM) profile scaled by floor area. | ADR-022 | `rollout.read_flat_factors` |
| Hot water | SAP 10.2 equations at Census occupancy, with storage losses and off-peak reheat. | ADR-023 | `demand.sap_hot_water`, `demand.archetype_hot_water` |
| Heat-pump sizing and refrigerant | Heat pump sized to the thermal peak from a list of sizes; refrigerant charge from size bands. | ADR-024 | `rollout.heat_pump_size_kw`, `rollout.charge_kg` |
| Sequencing rules | S0 converts each primary's homes in proportion to its archetype mix. S1 ranks archetypes by modelled gas emissions per home over 2025–2050, S2 by whole-life saving per kilowatt of peak, S3 ranks primaries by spare capacity relative to their remaining homes, and S4 ranks archetypes by smallest peak. "+" allows whole-house retrofit, chosen per home by the rule. | ADR-033 | `sequencing.simulate_rule`, `sequencing.proportional_schedule` |
| Rollout scenarios | Ra: no headroom limit. Rb: conversions beyond headroom wait D years for reinforcement. Rc: whole-house retrofit for all homes. Rd: switch to whole-house retrofit from a primary-specific year. | ADR-029 | `rollout.constrained`, `rollout.constrained_mixed` |
| S0 with reallocated allowance (S0r) | Proportional order, with allowance that constrained primaries cannot use in a year passed to primaries without a headroom limit, in proportion to their homes still to convert. | ADR-048 | notebook `08_spatial` (with `sequencing.proportional_schedule`) |
| Waiting times | Matching desired and actual cumulative conversions for each cell. | ADR-034 | `sequencing.waiting`, `equity.cell_outcomes` |
| Group outcomes | Groups (deprivation quintile, fuel poverty, tenure) built from primary–archetype cells and area shares. | ADR-035 | `equity.cell_composition`, `equity.group_summary` |
| Dense-and-late zones | LSOAs in the top fifth of heat-demand density and the top third for the share remaining on gas in 2045 under O1+. | ADR-039, ADR-047 | notebook `06b_maps` |

## 2. Linear programming

- **Problem:** the decision variable is the number of homes in each unit (primary, archetype, pathway) converted at the start of each year, 2025–2050.
- **Constraints:**
  - hourly design-day load of converted homes within each primary's headroom, with the empirical coincidence factor;
  - the annual installation allowance (the CCC pathway, scaled to each city);
  - the stock available in each unit;
  - for O4 and O5, parity floors: in each year, the cumulative share converted among the most deprived 20% and fuel-poor households (and, for O5, flats) is at least a set fraction (0.9 or 1.0) of the city's cumulative share.
- **Objectives:**
  - O1: minimise whole-life emissions;
  - O2: minimise overshoot of the localised carbon benchmark (the sum over years of direct emissions above that year's benchmark);
  - O4 and O5: O1 with parity floors.
- **Also supported:** a cap on total overshoot added to the O1 objective (O3).
- **Solver:** SciPy `linprog` with the HiGHS method; shadow prices are reported for the headroom and allowance constraints.
- **Non-linear check:** each schedule is rechecked against the non-linear capacity of its own archetype mix and re-solved with a tightened slack where it exceeds capacity by more than 1%.
- **ADR:** ADR-031, ADR-032, ADR-037, ADR-047.
- **Code:** `sequencing.Problem`, `sequencing.solve_lp`, `sequencing.shadow_prices`, `sequencing.round_schedule`, `screening.within_nonlinear`.

## 3. Statistical estimation

| Method | Used for | ADR | Code |
| --- | --- | --- | --- |
| Linear regression (energy signature) | Daily heat demand against outdoor temperature below 15.5 °C, to transfer the simulated profiles to each city's weather | ADR-020 | `demand.energy_signature` |
| Non-negative least squares (Lawson and Hanson) with bootstrap intervals | One space-heating factor per built-form group, fitted to observed LSOA gas use; checked on held-out LSOAs | ADR-021 | `calibration.nnls`, `calibration.fit_factors` |
| Least-squares curve fit | Coincidence decay c(N) = c∞ + b·N^−α, with α found by grid search, to extrapolate beyond 300 homes | ADR-025 | `capacity.fit_decay`, `capacity.curve_function` |
| Polynomial (quadratic) function | Air-source heat-pump COP against temperature lift | ADR-024 | `demand.ashp_cop` |

## 4. Simulation

| Method | Used for | ADR | Code |
| --- | --- | --- | --- |
| Random sampling without replacement | 200 random groups of trial homes for each group size on each of the ten coldest days, giving the median and 5th–95th percentile coincidence | ADR-025 | `capacity.coincidence` |
| Monte Carlo | Homes within headroom when homes connect in random order | ADR-027 | `capacity.homes_within` |

## 5. Distributional and spatial statistics

| Method | Used for | ADR | Code |
| --- | --- | --- | --- |
| Concentration index | Socioeconomic gradient of homes still on gas across LSOAs ranked by IMD 2025 | ADR-036 | `equity.concentration_index` |
| Erreygers correction | E = 4μC for an outcome bounded between 0 and 1 with mean μ, so that runs with different city-wide shares can be compared | ADR-036 | notebook `08_spatial` |
| Global Moran's I | Spatial clustering of the share still on gas | ADR-044 | `spatial_stats.moran` |
| Bivariate Moran's I | IMD score against the share still on gas in neighbouring LSOAs | ADR-044 | `spatial_stats.moran_bv` |
| Local Moran's I (LISA) and bivariate local Moran's I | Local clusters and outliers | ADR-044 | `spatial_stats.local_moran` |
| Spatial weights | Queen contiguity (main) and six nearest neighbours (check), row-standardised | ADR-044 | `spatial_stats.queen_neighbours`, `spatial_stats.knn_neighbours`, `spatial_stats.weights` |
| Permutation inference | Pseudo p-values for global and local statistics (conditional permutation for local) | ADR-044 | `spatial_stats.py` |
| Within-primary permutation | LSOA values permuted only among LSOAs of the same primary, as a reference for global and bivariate Moran's I that keeps every difference between primary catchments | ADR-049 | notebook `08_spatial` |
| Multiple-testing correction | Benjamini–Hochberg false discovery rate (local clusters); Holm (families of global tests) | ADR-044 | `spatial_stats.fdr`, `spatial_stats.holm` |
| Spearman correlation with permutation p-values | Calibration error against IMD and fuel poverty; headroom against deprivation by primary | ADR-021, ADR-045 | notebooks `03c_calibration`, `08_spatial` |
| Bootstrap intervals | 95% intervals for the primary-level Spearman correlations, resampling primaries with replacement | ADR-045 | notebook `08_spatial` |
| Gini coefficient and coefficient of variation | Inequality across primaries of deployable headroom per gas-heated home and of the share within headroom | ADR-045 | notebook `08_spatial` |

## 6. Sensitivity analysis

- **Method:** Morris elementary-effects screening of ten inputs across seven outputs; 20 trajectories selected from 200 candidates to maximise spread; μ* with bootstrap intervals.
- **ADR:** ADR-040, ADR-041.
- **Code:** `screening.morris_candidates`, `screening.select_trajectories`, `screening.elementary_effects`, `screening.bootstrap_mu_star`.

## 7. Counterfactual decomposition

- **Method:** each strategy is run with deployable headroom and with no headroom limit. Network effect = Y(S0, headroom) − Y(S0, no limit); allocation effect = Y(O, no limit) − Y(S0, no limit); interaction = the remainder; pathway effect = Y(O1+) − Y(O1).
- **Interpretation:** a model-based counterfactual, not causal identification. For ratio statistics (Moran's I, bivariate Moran's I, the concentration index), the interaction also absorbs the non-additivity of the index.
- **Reference with reallocated allowance:** the network component and interaction are also computed against S0r, which separates allowance left unused by S0 from headroom limits on where homes convert.
- **ADR:** ADR-043, ADR-048.

## Why no machine learning

- **Traceability:** the study separates network, allocation and interaction effects, which requires a transparent rule or a stated objective and constraints for every schedule.
- **No outcome data:** no observed large-scale heat-pump rollout exists from which to train a predictive model of conversion timing.

## Inputs from earlier studies

The hourly delivered-heat and cooling/ventilation profiles for each archetype come from the author's earlier EnergyPlus simulations, which are physics-based building-energy simulations, and the embodied and operational carbon values from the author's earlier archetype carbon studies (ADR-019, ADR-024). LANTERN does not run these simulations.
