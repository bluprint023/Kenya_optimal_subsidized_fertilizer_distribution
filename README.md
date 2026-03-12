# Kenya NFSP Allocation Model
### Modelling Optimal County-Level Distribution of Kenya's National Fertilizer Support Programme

[Read the more detailed article on Substack](https://gabagool21.substack.com/p/who-gets-kenyas-subsidized-fertilizer)
---

## Overview

Kenya's National Fertilizer Support Programme (NFSP) distributes 3.5 million 50kg bags of subsidised fertilizer across 41 of 47 counties annually. Research confirms approximately 65% of this flows to Rift Valley counties — a concentration that has persisted across successive programme cycles. Tegemeo Institute and Egerton University (2024) found that NFSP allocation has gone predominantly to counties where 85–97% of farmers already use inorganic fertilizer and private markets are well-developed: precisely where a government subsidy adds the least marginal value.

This project builds two competing allocation models — one optimising for **equity**, one for **agricultural productivity** — and compares them against the modelled current pattern across all 47 counties to identify which counties are underserved, where the two objectives converge, and where they genuinely conflict.

---

## Policy Question

> Given Kenya's 3.5 million available 50kg bags of subsidised fertilizer, what is the optimal county-level allocation — and how does the answer change depending on whether the programme prioritises **welfare outcomes** or **national yield gain**?

---

## Data Transparency Note

County-level NFSP distribution records are **not in the public domain**. This is itself a policy finding — a national programme distributing approximately KES 3.55 billion (~$23M USD) annually has no publicly accessible county-level distribution data.

The **modelled current pattern** used in this analysis replicates the verified 65% Rift Valley regional share (Njagi et al., 2024) at county level using household-proportional distribution within the Rift. It is a modelled proxy, not verified administrative data. All findings are prescriptive (what *should* happen) rather than descriptive (what *does* happen).

---

## Repository Structure

```
kenya-nfsp-allocation/
│
├── data/
│   ├── Maize-Production-2012-2020-Combined.xlsx      # NIPFN / MoALD
│   ├── 2019-Kenya-population-and-Housing-Census-...  # KNBS
│   └── (poverty rates hardcoded from KNBS 2022 PDF)
│
├── outputs/
│   ├── kenya_fertilizer_allocation_master.csv        # Full county-level results
│   ├── 01_county_ranking.png                         # Chart 1
│   ├── 02_model_divergence.png                       # Chart 2
│   ├── 03_poverty_vs_yield_gap.png                   # Chart 3
│   └── 04_rift_valley_shares.png                     # Chart 4
│
├── kenya_fertilizer_analysis.ipynb                   # Main analysis notebook
├── kenya_fertilizer_brief.docx                       # Policy brief (5 sections)
└── README.md
```

---

## Data Sources

| Dataset | Source | Coverage |
|---|---|---|
| Maize production by county | NIPFN / Ministry of Agriculture & Livestock Development | 2012–2020 (2019 absent) |
| Population & households by county | Kenya National Bureau of Statistics — 2019 Census | 2019 |
| Poverty headcount rate by county | KNBS — Kenya Poverty Report 2022 | 2022 |
| ASAL county classification | Government of Kenya official designations | Current |
| Regional NFSP distribution (~65% Rift Valley) | Njagi et al. (2024); Tegemeo/Egerton (2024) | 2023 programme cycle |
| Total bags (3.5M) & counties covered (41) | IFPRI/CGIAR rapid assessment | 2023 |

---

## Methodology

### Equity Model
Allocates bags proportionally to a weighted score per county:

| Variable | Weight | Rationale |
|---|---|---|
| Poverty headcount rate (KNBS 2022) | 55% | Primary signal — subsidy should reach farmers who cannot access fertilizer at market price |
| Total farming households | 30% | Scale of need |
| ASAL classification | 15% | Structural vulnerability |

**Exclusions:** Nairobi City is excluded from the equity model. Its 16.5% poverty rate (lowest in Kenya) and peri-urban character make it an inappropriate equity priority for an agricultural input programme.

### Productivity Model
Allocates bags proportionally to a weighted score per county:

| Variable | Weight | Rationale |
|---|---|---|
| Yield gap (below national 90th percentile) | 50% | Primary signal — marginal return per bag |
| Harvested area (HA) | 30% | Scale of potential gain |
| Farming households | 20% | Delivery reach |

**Exclusions:** Counties with fewer than 15,000 hectares of harvested area receive zero productivity allocation. This prevents structurally arid or urban counties from ranking highly on yield gaps that are climatically irreversible rather than input-addressable.

### Modelled Baseline
- Rift Valley counties receive 65% of total bags, distributed proportionally by household count within the Rift
- All other 37 counties share the remaining 35% equally
- Source for 65% figure: Njagi et al. (2024)

---

## Key Findings

**1. The Rift Valley concentration is indefensible under either objective.**  
Both models reduce the Rift Valley share from 65% to ~22% (equity) and ~24% (productivity). The productivity model retains Trans Nzoia and Uasin Gishu at high priority — but on agronomic grounds (genuine yield gap), not as a carryover of historical precedent.

**2. The two models point at largely different counties.**  
Comparing top-10 county lists reveals only one county — **Kitui** — appearing under both frameworks. This is a substantive finding: the equity and productivity objectives identify fundamentally different priority counties, meaning any reform requires an explicit policy choice about what the programme is *for*.

**3. Kitui is the single convergence county.**  
57.8% poverty rate, the largest yield gap in the dataset (2.25 MT/HA), and a substantial smallholder farming population. Reallocation toward Kitui simultaneously improves welfare outcomes and national productivity. It is analytically uncontested.

**4. ASAL counties require a different instrument.**  
Turkana (82.7% poverty), Mandera, Garissa, Wajir, Samburu, Marsabit, and Tana River rank at the top of the equity model but receive zero allocation under the productivity model. The binding constraint in these counties is not fertilizer price — it is infrastructure, agropastoral land use, and structural climate vulnerability. Directing NFSP bags here satisfies a poverty-headcount metric without delivering proportionate welfare improvements.

**5. Model agreement on direction:**
- 24 counties: both models recommend **more** than the current pattern
- 10 counties: both models recommend **less** (primarily Rift Valley)
- 13 counties: genuine trade-offs where objectives conflict (~28% of all counties)

---

## Output: Master CSV

`outputs/kenya_fertilizer_allocation_master.csv` contains one row per county with the following columns:

| Column | Description |
|---|---|
| `county` | Canonical county name |
| `total_households` | 2019 census households |
| `poverty_headcount_pct` | KNBS 2022 poverty rate |
| `avg_yield_mt_ha` | Average maize yield 2012–2020 |
| `yield_gap` | Gap below national 90th percentile |
| `is_asal` | 1 = ASAL county |
| `equity_score` | Normalised equity model score |
| `equity_bags` | Bags allocated under equity model |
| `equity_bags_per_hh` | Bags per household (equity) |
| `productivity_score` | Normalised productivity model score |
| `productivity_bags` | Bags allocated under productivity model |
| `productivity_bags_per_hh` | Bags per household (productivity) |
| `baseline_bags` | Bags under modelled current pattern |
| `equity_vs_baseline` | Equity bags minus baseline bags |
| `productivity_vs_baseline` | Productivity bags minus baseline bags |
| `both_agree_more` | 1 = both models recommend more than baseline |
| `both_agree_less` | 1 = both models recommend less than baseline |

---

## Limitations

- The modelled current pattern is derived from regional-level data, not county administrative records
- The productivity model is maize-centric; counties with significant non-maize activity (Kilifi, Kwale, coastal counties) may be underranked
- Kiambu appears in the productivity top 10 on yield gap data, but its low poverty rate (19.9%) and peri-urban character suggest subsidy benefit would accrue primarily to commercial rather than smallholder farmers
- Poverty data (2022) and production data (2012–2020) are not contemporaneous
- Model weights reflect analytical judgement — sensitivity analysis on alternative weight specifications was not conducted

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/yourusername/kenya-nfsp-allocation.git
cd kenya-nfsp-allocation

# Install dependencies
pip install pandas numpy matplotlib seaborn scipy openpyxl

# Launch notebook
jupyter notebook kenya_fertilizer_analysis.ipynb
```

Run all cells sequentially. Charts and the master CSV are saved to `outputs/` automatically.

> **Note:** The poverty headcount rates are hardcoded from the KNBS 2022 Poverty Report PDF (not machine-readable). Values are documented with citations inside the notebook.

---

## References

- Kenya National Bureau of Statistics (2019). *2019 Kenya Population and Housing Census: Population, Households and Density by County.* KNBS, Nairobi.
- Kenya National Bureau of Statistics (2022). *The Kenya Poverty Report 2022.* KNBS, Nairobi.
- Ministry of Agriculture and Livestock Development / NIPFN (2022). *Maize Production by County 2012–2020.* Government of Kenya.
- Njagi, T. et al. (2024). *Rapid Assessment of Kenya's National Fertilizer Support Programme.* IFPRI/CGIAR, Nairobi.
- Tegemeo Institute / Egerton University (2024). *Fertilizer Use and Market Development in Kenya: County-Level Evidence.* Egerton University, Njoro.

---

## Policy Brief

A full five-section policy brief [Substack article](https://gabagool21.substack.com/p/who-gets-kenyas-subsidized-fertilizer) is live on Substack. It serves as a full writeup of the project.
