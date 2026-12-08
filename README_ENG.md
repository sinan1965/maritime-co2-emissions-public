# Maritime CO₂ Forecasting: Machine-Learning-Based CO₂ Emission Estimation Using İzmit Bay Vessel Traffic Data

## Combined Technical Project Report — English Version

This report brings together the data-exploration stage and two distinct experimental tracks. Experiment A examines the baseline model and incremental feature engineering. Experiment B covers the engine-power–transit-duration product, extended modelling experiments, feature engineering, and hyperparameter tuning. The two tracks are presented separately so that their respective methodologies and findings remain distinct.

# Part I — Data Exploration

## 1. Purpose and scope of the data exploration

The purpose of the data-exploration stage was to understand the vessel-movement data available for the maritime CO₂ modelling project, assess the quality and structure of the variables, construct the calculated target `Ept`, and establish the data foundations for the subsequent machine-learning experiments.

A central distinction governs the interpretation of this work: `Ept` is a **formula-derived estimate**, not an independently measured CO₂ emission value. The subsequent modelling task is therefore to investigate how effectively machine-learning models can reproduce the predefined calculation framework from the available vessel and voyage characteristics. It is not an independent validation of real-world vessel emissions, nor the development of a new physical emissions model.

The exploration was organized around three substantive questions:

1. **Target distribution:** What is the distribution of `Ept`, and how does its original scale compare with its logarithmic representation?
2. **Formula-input relationships:** How are engine power, voyage duration and their derived product related to the calculated target?
3. **Vessel characteristics and data quality:** How are vessel characteristics and vessel categories represented, and what data-quality considerations affect the interpretation and modelling of the records?

The findings in this part provide the context for the modelling design described in Part II.

## 2. Source data and observation scope

### 2.1 Source records

The working dataset was assembled from six source tables covering April, May and June 2026. For each month, the source material included departure and waiting records.

These monthly records were brought together to create a common dataset of vessel movements. The resulting observations represent movements captured in the available source records and should not be interpreted as a complete representation of all vessel activity over a longer annual period.

### 2.2 Observation unit and vessel identification

The analysis distinguishes between a vessel and an individual movement record. A vessel can appear in multiple records, so the number of observations is not equivalent to the number of distinct vessels.

`IMO_kodu` was retained as the vessel identifier. It supports the identification of repeated observations belonging to the same vessel and later serves as the grouping variable in vessel-grouped model validation. It was not used as a predictive feature in the modelling experiments.

### 2.3 Observation period and scope limitation

The available records cover three months. Consequently, the dataset provides a bounded view of vessel movements during the source period. It does not establish how the observed patterns vary across a complete annual cycle, different seasons, or maritime operating conditions not represented in these records.
