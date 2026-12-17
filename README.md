# MSc-Thesis-Reanalysis

This project aims to reanalyse the results from my MSc thesis, identify gaps, and derive data-driven decisions.

This project is in 3 sections:

- Characterisation of solid waste
- Leachate pollution assessment
- Polybrominated Diphenyl Ethers (PBDEs) Determination

## Exploratory Data Analysis

1. **Daily Waste Composition**:
  Hazardous Waste Concentration: Hazardous Waste reaches 3,000 kg/day at Solus versus 50 kg/day at Ewu-Elepe. This is a 60× mass difference (1.00% vs. 0.25% of implied intake).
  <img width="948" height="703" alt="waste_composition" src="https://github.com/user-attachments/assets/3fb94839-38fc-4334-a52c-4bd46d924d8c" />

2. **Leachate Pollution Assessment**:
  - **Chloride Dominance**: Chloride accounts for 68.1% of Solus's weighted score (3.840 / 5.641) and 64.1% of Ewu-elepe's (4.800 / 7.491), exceeding the 100 mg/L standard by 84.2× at Solus and 270.0× at Ewu-elepe. Combined with TDS (6.19× standard at Ewu-elepe; 1.90× at Solus), high dissolved salts are the primary driver of the index gap between sites.

  - **Ammonia / Organic Nitrogen & COD Proximity**: TKN exceeds the 100 mg/L limit by 3.36× (Solus) and 3.52× (Ewu-elepe), while COD (236 mg/L and 248 mg/L) sits just under the 250 mg/L ceiling (0.94×–0.99×), leaving almost no buffer against discharge non-compliance.

  - **Decision Implication**: Leachate management at both dumpsites cannot rely solely on basic organic reduction; treatment train design must address high chloride/TDS loads and nitrogen (TKN) alongside containment/liners to prevent groundwater salinisation and plume migration—with Ewu-Elepe requiring urgent attention to concentrated leachate strength despite its smaller daily intake.

    <img width="941" height="703" alt="lpi" src="https://github.com/user-attachments/assets/41932dba-ebc0-4734-a7b5-c5ebb5d31165" />

3. **PBDEs Concentration**:
  - **Sensitivity & Control**: Because 75% of congener cells are NaN, substituting 0.5 × min_detected shifts composite sums only marginally (e.g., 0.024 to 0.039 in Leach S), confirming that conclusions are driven by detected peaks rather than imputation. Notably, elevated readings in Plant C (69.556) and Soil C1 (7.440) indicate that reference-site selection must be scrutinised before attributing all PBDE burden strictly to local dumpsite emissions.

  - **Decision Implication**: Prioritise vegetation/biota and surface soil exposure assessment (especially around Solus and nearby plant pathways) and audit control-site selection (C1/C) to separate dumpsite-specific releases from regional atmospheric or agricultural/industrial background.

  <img width="945" height="701" alt="pbde" src="https://github.com/user-attachments/assets/30c85c0b-333c-4740-aba8-08e06662fc38" />


## Cross-Data Synthesis

1. **Waste-to-Leahate Risk Mapping**:
   Volume-Strength Decoupling: Despite receiving 15× less daily waste, Ewu-elepe produces 3.2× more concentrated Chloride and TDS in leachate. In waste-management practice, smaller or older/unlined cells with lower rainwater dilution or higher evaporative concentration often yield higher leachate salinity than larger, high-turnover sites.

   <img width="949" height="698" alt="cross_dataset_synthesis" src="https://github.com/user-attachments/assets/869c493b-9781-4706-9839-697ced5c2f6b" />

2. **Statistical Hypothesis & Correlation Between PBDEs and Composite Sampling**:
  - **Matrix Effect Is Statistically Significant (Kruskal-Wallis across 4 Media)**: Comparing ΣPBDE across Plant, Soil, Water, and Leachate yields H = 7.9545, p = 0.0470, confirming statistically significant concentration differences across environmental compartments (Plant > Soil > Water > Leachate).

  - **Site Group Effect Is Not Statistically Significant (Kruskal-Wallis across 3 Sites)**: Comparing ΣPBDE across Control, Solus, and Ewu-Elepe yields H = 1.5985, p = 0.4497, driven by high within-site variation across media and elevated readings in Control (Plant C = 69.556, Soil C1 = 7.440).

  - **Composite Sample Size vs. BDE 47 Detection**: No of Samples correlates strongly with BDE 47 concentration (Spearman rho = 0.915, p = 0.0001; Pearson r = 0.763, p = 0.0063), because multi-sample soil composites (Soil S1 with 20 samples, Soil E1 with 10 samples, Soil C1 with 5 samples) consistently captured trace BDE 47 (0.223–1.115), whereas single-sample plant and water composites largely missed it (NaN).

  - **Co-Occurrence of Higher-Brominated Congeners**: BDE 153 and BDE 183 show moderate rank correlation (Spearman rho = 0.500, p = 0.1173) and extreme linear co-linearity (Pearson r = 0.995, p < 0.0001), driven almost entirely by their simultaneous spike in Plant S1 (BDE 153 = 29.328, BDE 183 = 69.679).

    <img width="935" height="702" alt="PBDE_congener_correlation" src="https://github.com/user-attachments/assets/d972c627-11b3-45cb-b9cf-add1f1fe365f" />


3. **Multi-Media Screening**:
  - Leachate-to-Soil Retention (Soil / Leachate): Soil retains 72.9× more ΣPBDE than leachate at Solus (1.750 vs. 0.024) and 107.6× at Ewu-elepe (2.368 vs. 0.022), matching PBDEs' hydrophobic, low-solubility chemistry (strong sorption to organic matter rather than aqueous leaching).

  - Soil-to-Plant Accumulation (Plant / Soil): At Solus, Plant S1 (151.583) is 86.6× higher than Soil S1 (1.750) and contains BDE 154, BDE 153, BDE 183, and BDE 209 congeners, which are absent in Soil S1. This pattern points toward the deposition of airborne dust/particulates or open-burning ash from Solus's 120,000 kg/day nylon/plastics and 3,000 kg/day hazardous waste streams rather than pure root uptake from bulk soil.

    <img width="942" height="702" alt="multi_media_screening" src="https://github.com/user-attachments/assets/ad0ba23d-6be1-4d8c-aa8f-d6e643046e45" />


## Conclusion

- Waste Intake Scale Does Not Dictate Leachate Strength.

- Chloride, Nitrogen, and Borderline COD Drive Leachate Risk.

- PBDEs Accumulate Predominantly in Biota and Soil Rather Than Leachate.

- Data Completeness and Composite Sampling Shape Statistical Power.



## Recommendation


- At Ewu-Elepe, prioritise leachate containment, impermeable base/cap liners, stormwater diversion, and treatment targeting high salinity (Chloride, TDS) and nitrogen (TKN), as well as preventing COD from breaching the 250 mg/L threshold.

- At Solus, pair high-volume material recovery (Nylon, Plastics, Metal) and dedicated Hazardous Waste segregation (3,000 kg/day) with controls against open burning and windblown dust/particulates, given the 151.583 ΣPBDE reading in Plant S1.

