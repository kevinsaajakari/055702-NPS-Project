# 055702-NPS-Project

Group project for the **Nonparametric Statistics** course, including data, code, and analysis to model and forecast passenger entry flows in the Paris rail network for soon-to-open stations.

------------------------------------------------------------------------

## Introduction

### Context & Stakeholder Focus

The Paris Region (Île-de-France) operates the largest public transportation network in Europe, managed by **Île-de-France Mobilités (IDFM)** and used daily by roughly ten million commuters across metro, tram-train, commuter rail (RER), and regional train lines. [1]

When planning the launch of **soon-to-open stations** (such as new extensions or Grand Paris Express hubs), IDFM **Operations & Station Planning managers** face a critical resource-allocation challenge before historical validation data exist: \* **Staff Shift Planning:** Determining optimal staffing levels and shift schedules across the day to handle peak passenger arrivals efficiently. \* **Commercial & Advertising Pricing:** Estimating expected passenger exposure to define appropriate pricing tiers for in-station advertising spaces.

By transferring knowledge from existing stations with similar urban and network characteristics, we aim to forecast both expected passenger volume and hourly arrival dynamics at newly opened stations.

### Data

Our dataset contains the average hourly distribution of entry validations across different day types for stations of the IDFM rail network during the second quarter (*2ème trimestre*) of 2026 [2], covering **763 stations** across five day categories: \* **WD:** Working day (outside school holidays) \* **WDSH:** Working day during school holidays \* **SA:** Saturday (outside school holidays) \* **SASH:** Saturday during school holidays \* **SUPH:** Sunday and bank holidays

For each station $s \in S$, day type $d \in D$, and hourly slot $t$, we observe both the **total daily validation volume** (magnitude) and the **relative hourly validation profile** $x_t^{s,d} \in [0, 100]$. Because hourly profiles sum to $100\%$ over the active service window, the profile curves are *compositional*:

$$\forall s \in S, \forall d \in D, \quad \sum_{t \in T} x_t^{s,d} = 100$$

To avoid numerical distortions associated with log-ratio transformations in the presence of structural zeros (e.g., night hours when rail services are closed), we restrict the active time domain $T$ by excluding time slots with a high proportion of zeros before applying the **Centered Log-Ratio (CLR)** transformation.

------------------------------------------------------------------------

## Research Objective & Specifications

> **Research Question:** How can we leverage historical entry curves and local station characteristics to forecast passenger traffic magnitude and daily distribution at soon-to-open rail stations, supporting data-driven staff scheduling and advertising pricing?

### Core Specifications

- **Traffic Forecasting:** Predict passenger entry curves throughout the day using historical station-entry data and functional regression models.
- **New Station Planning:** Transfer patterns from existing stations to soon-to-open stations using spatial, demographic, and network covariates.
- **Shift Optimisation:** Identify peak hours, low-traffic windows, and turning points in passenger arrivals to structure station staff shifts.
- **Advertising Pricing Tiers:** Classify expected station exposure to support commercial valuation of advertising spaces.

------------------------------------------------------------------------

## Analytical Workflow

To capture distinct and complementary dimensions of station usage, we decouple the problem into two separate analytical tracks:

### A. Traffic Magnitude (*How many* passengers enter a station?)

1.  **Exploratory Magnitude Analysis:** Apply **Classical PCA** on daily validation totals across dataset covariates to characterize station scale and baseline volume differences.
2.  **Functional & Quantile Regression:** Use **Functional Regression** (evaluating the `fregress` R framework) to predict expected passenger entry curves from station and local environmental covariates, complemented by **Quantile Regression** to estimate upper and lower traffic bounds (e.g., peak vs. baseline scenarios).

### B. Temporal Distribution (*How* is traffic distributed across the day?)

1.  **Compositional Representation:** Retain the CLR-transformed hourly profiles over the restricted active-hour domain $T$ to preserve relative temporal dynamics independently of station size.
2.  **Functional PCA (FPCA):** Apply **FPCA** to the compositional curves to extract the dominant modes of daily variation (e.g., commuter morning/evening peaks vs. midday/leisure profiles) and associate them with station profiles.

------------------------------------------------------------------------

## Data Processing Pipeline

``` mermaid
flowchart TD
    %% ================= PREPROCESSING =================
    subgraph P["📄 preprocessing.Rmd"]
        direction TB
        subgraph P_IN["Inputs (source_data/)"]
            P1["validations-reseau-ferre-profils-horaires-par-jour-type-2eme-trimestre.csv"]
            P2["validations-reseau-ferre-nombre-validations-par-jour-2eme-trimestre.csv"]
            P3["fr-en-calendrier-scolaire.csv (Zone C, excluding Enseignants)"]
            P4["jours_feries_metropole.csv"]
        end

        subgraph P_OPS["Key Operations"]
            O1["<b>Curve Profiles:</b> recover PTE D.BAGNOLET record, translate columns, map time_slot (0–23) & day_cat (WD, WDSH, SA, SASH, SUPH)"]
            O2["<b>Cleaning & Normalization:</b> drop 'Inconnu' & NA time_slots, set connection_id = 0 for Orly, fill missing hours with 0.01, normalize sums to 100%"]
            O3["<b>Profile Containers:</b> build 3D array (stations × day_cat × time_slot) & apply Centered Log-Ratio transform (array_3d_clr)"]
            O4["<b>Curve Magnitude:</b> aggregate daily validations, assign day_cat (weekdays/holidays/bank holidays), compute mean_daily_entries"]
            O5["<b>Merge & Final Matrix:</b> join profiles + daily means, compute nb_entering, build final 3D array on nb_entering"]
        end

        subgraph P_OUT["Outputs (processed_data/)"]
            PO1["cleaned_data.csv"]
            PO2["stations.csv"]
            PO3["array_3d.rda"]
            PO4["array_3d_clr.rda"]
        end

        P1 --> O1 --> O2 --> O3 --> O5
        P2 & P3 & P4 --> O4 --> O5
        O2 --> PO2
        O3 --> PO4
        O5 --> PO1 & PO3
    end

    %% ================= COORDINATES =================
    subgraph C["📄 coordinates.Rmd"]
        direction TB
        subgraph C_IN["Inputs"]
            C1["cleaned_data.csv (from processed_data/)"]
            C2["IDFM API: zones-de-correspondance (CSV via URL)"]
        end

        subgraph C_OPS["Key Operations"]
            CO1["<b>Base Cleaning:</b> uppercase station_name, map Orly (Terminaux 1-2-3) ZdCId where connection_id == 0"]
            CO2["<b>Duplicate Check:</b> flag rows > 24 per (day_cat, station_name) & multiple station_ids sharing the same connection_id"]
            CO3["<b>CRS Transformation:</b> convert ZdC coordinates from EPSG:2154 (Lambert 93) to EPSG:4326 (longitude, latitude)"]
            CO4["<b>Join & Validation:</b> left join on connection_id = ZdCId (many-to-one), check missing longitudes, drop redundant ZdC fields"]
        end

        subgraph C_OUT["Output (processed_data/)"]
            COUT1["data_cleaned_with_coordinates.csv"]
        end

        C1 --> CO1 --> CO2 --> CO4
        C2 --> CO1 & CO3 --> CO4 --> COUT1
    end

    PO1 -.-> C1
```

### Sources

[1] [IDFM's Website](https://www.iledefrance-mobilites.fr/decouvrir/nos-missions){.uri}

[2] [IDFM Open Data](https://data.iledefrance-mobilites.fr/explore/dataset/validations-reseau-ferre-profils-horaires-par-jour-type-2eme-trimestre/table/?sort=-code_stif_arret)
