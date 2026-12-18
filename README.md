# Asset-Based Urban Planning: The Case of Vancouver

My final term paper for **ECON 364A: The Economics of Sustainable Development** at the University of British Columbia (December 2021), along with the Jupyter notebook I used for the census analysis.

📄 **Paper:** [`Final Paper - ECON364A - Eli Carlin-Coleman-1.pdf`](Final%20Paper%20-%20ECON364A%20-%20Eli%20Carlin-Coleman-1.pdf)
📓 **Analysis:** [`Final_Project.ipynb`](Final_Project.ipynb)

---

## Summary of the paper

As cities look to tackle the threats of overcrowding and climate change, they increasingly turn to a **density-as-sustainability** model. In this paper I show that traditional urban planning is incompatible with the principles of sustainability, using evidence from Vancouver, British Columbia. I suggest an asset-based approach may be more effective.

**Argument**

- Following Barbier (1987) and Sachs et al. (2019), I treat sustainability as having **ecological, economic, and social** systems, with a qualitative dimension that cannot be fully measured.
- The literature (Huang et al., 2020; Rice et al., 2020; Berghauser Pont et al., 2020) shows that densification does reduce operational energy use, increase public transit adoption locally, and provide funds for cities. However, the **gentrification** associated with densification degrades the sustainability of cities through increased scope three emissions, poorer health outcomes, and poorer ecology.
- I argue that traditional **needs-based** urban planning is inconsistent with sustainable development, and I discuss **Asset-Based Community Development (ABCD)** (Mathie & Cunningham, 2003) as an alternative. ABCD recognises the strengths inherent in a community and uses extensive consultation to understand its preferences and prioritise trade-offs.

**Case study: three Vancouver neighbourhoods**

| Neighbourhood | Census division(s) | Role in the study |
|---|---|---|
| **Southeast False Creek** | 9330049.01 | Developed in the EcoDensity era (2010), led by the Real Estate Services Division with a traditional, needs-based approach |
| **Norquay** | 9330017.01 + 9330017.02 | Redeveloped in the Greenest City era (approved 2010, construction from 2013) after extensive community consultation; the project that comes closest to ABCD |
| **Kensington-Cedar Cottage** | 9330034.01 + 9330034.02 | Control population: similar history, but no major projects since its 1990s community vision plan |

**Findings**

- **Southeast False Creek** underwent the greatest increase in density, primarily through high-rise condo construction. This resulted in increased active transit, but the neighbourhood shows signs of gentrification: median incomes increased, and diversity increased less than in the comparison region. It also has less greenspace (15.2%, compared with 34.7% in Kensington-Cedar Cottage) and less subsidized housing. The evidence shows this project is inconsistent with significant aspects of economic, social, and ecological sustainability, agreeing with my hypothesis.
- **Norquay** is less clear. There is an increase in higher-density units, but no other significant divergence from the comparison region. The 2016 census came only three years after construction began, so it may have been collected too early to show an effect. The evidence from Norquay must be considered **inconclusive**, and I suggest repeating the analysis with the 2021 census.

---

## What the notebook does

I used `Final_Project.ipynb` to turn the raw Statistics Canada census profiles into the figures in the paper.

1. **Load the data.** It reads the 2006 and 2016 Census Profile CSVs for the five census divisions in [`CensusData/`](CensusData). The two years have different file layouts, so each is parsed separately.
2. **Clean it.** `prune_db()` trims each profile to the characteristics used in the paper and keeps only the topic, characteristic, and value columns.
3. **Combine census divisions into neighbourhoods.** Norquay and Kensington-Cedar Cottage each cover two divisions. To combine them, I summed all statistics representing totals and took a **population-weighted mean** of average or percentage values.
4. **Match variables across census years.** `get_stat()`, `get_stat_2006()`, and `get_stat_2016()` look up the same measure in both years, even though the 2006 and 2016 censuses name their topics and characteristics differently, and return a tidy 2006-vs-2016 table.
5. **Plot each indicator.** One bar chart per indicator, comparing all three neighbourhoods:
   - Population and housing density
   - Dwelling type (single-detached, duplex, low-rise, high-rise, …)
   - Visible-minority composition
   - Commute by mode (private vehicle, public transit, walked or biked)
   - Median after-tax income (nominal in the notebook; the paper's figure converts it to 2021 dollars using CPI)
   - 2016-only measures: subsidized housing, suitability of dwelling, shelter cost burden

### Sample output

**Population density (residents per square kilometer), 2006 vs. 2016.** Southeast False Creek moves from the least densely populated neighbourhood to the most densely populated. Kensington-Cedar Cottage and Norquay each show modest increases.

![Population density by neighbourhood, 2006 vs 2016](images/housing_density.png)

**Dwelling type, 2006 vs. 2016.** Southeast False Creek more than doubled its housing (+123%), with a considerable increase in high-rise residential buildings (orange). Norquay (+19%) and Kensington-Cedar Cottage (+14%) each show modest increases, with Norquay showing the largest increase in duplexes.

![Dwelling type by neighbourhood, 2006 vs 2016](images/dwelling_types.png)

> [!NOTE]
> **Errata.** The PDF is the paper as I submitted it, minus the course cover sheet, so I have left the text unchanged. It contains two errors, which the figures above correct:
>
> - **Figure 6** is labelled "Units per km^2", and the text describes it as the number of housing units per square kilometre. It actually shows **residents** per square kilometre.
> - **Figure 7** overstates the 2006 dwelling totals for Kensington-Cedar Cottage and Southeast False Creek. In the notebook, I converted the 2006 percentages for those two neighbourhoods to counts using Norquay's dwelling total by mistake. The actual 2006 totals are 3,735 and 3,465, not about 4,140. The share of each dwelling type is unaffected. As a result, the paper understates the growth in Southeast False Creek (+123%, not +86%), and Kensington-Cedar Cottage shows a modest increase (+14%) rather than "little change".
>
> **Neither error changes my findings.** Southeast False Creek still underwent by far the greatest increase in density, primarily through high-rise construction. Norquay still shows no significant divergence from the comparison region, so the evidence for the asset-based approach remains inconclusive. I have also left the notebook as submitted; the corrected figure comes from re-running its code with each neighbourhood's own 2006 total.

---

## Repository layout

```
.
├── CensusData/                 # Statistics Canada Census Profiles, 2006 & 2016 (5 census divisions)
├── images/                     # README figures, re-plotted from the notebook's data
├── Final_Project.ipynb         # Data processing and plotting
└── Final Paper - ECON364A - ….pdf
```

## Running the notebook

Requires Python with `pandas`, `numpy`, `matplotlib`, and Jupyter:

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook Final_Project.ipynb
```

> **Note:** The notebook was written in 2021 and uses `DataFrame.append`, which was removed in pandas 2.0. Run it with `pandas<2.0`, or replace those calls with `pd.concat`.

## Data sources

- Statistics Canada, *Census Profile, 2006 Census* (2007) and *Census Profile, 2016 Census* (2017)
- Statistics Canada, *Consumer Price Indexes for Canada, Monthly* (V41690973), used for the inflation adjustment
- Esri (2016), *Metro Vancouver Green Space*, ArcGIS, used for the greenspace comparison in the paper

The full reference list is in the paper.
