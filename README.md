# Asset-Based Urban Planning: The Case of Vancouver

Final term paper for **ECON 364A: The Economics of Sustainable Development** at the University of British Columbia (December 2021), plus the Jupyter notebook used for its census analysis.

📄 **Paper:** [`Final Paper - ECON364A - Eli Carlin-Coleman-1.pdf`](Final%20Paper%20-%20ECON364A%20-%20Eli%20Carlin-Coleman-1.pdf)
📓 **Analysis:** [`Final_Project.ipynb`](Final_Project.ipynb)

---

## Summary of the paper

Cities increasingly promote **density-as-sustainability**: the idea that building denser neighbourhoods lowers emissions, supports public transit and makes housing more affordable. The paper asks whether that idea holds up, using Vancouver as a case study.

**Argument**

- Drawing on Barbier (1987) and Sachs et al. (2019), sustainability has **ecological, economic and social** dimensions. It also has a qualitative side that each community values differently.
- The literature (Rice et al., 2020; Huang et al., 2020; Berghauser Pont et al., 2020) finds that densification does improve transit use, operational energy use and public finances. It also tends to bring **gentrification**, displacement, higher consumption-driven ("scope three") emissions, and worse ecological, social and health outcomes.
- Traditional **needs-based** planning focuses on a few measurable targets and can't balance these trade-offs. The paper proposes **Asset-Based Community Development (ABCD)** (Mathie & Cunningham, 2003) instead: start from a community's existing strengths and preferences, consult widely, and invest in social, ecological and economic capital together.

**Case study: three Vancouver neighbourhoods**

| Neighbourhood | Census tract(s) | Role in the study |
|---|---|---|
| **Southeast False Creek** | 9330049.01 | Developed in the EcoDensity era (c. 2010): a top-down, needs-based approach run by the city's real estate division |
| **Norquay** | 9330017.01 + 9330017.02 | Redeveloped under Greenest City (approved 2010, built from 2013) after extensive community consultation, which comes closest to an asset-based model |
| **Kensington-Cedar Cottage** | 9330034.01 + 9330034.02 | Control: similar history and location, but no major redevelopment |

**Findings**

- **Southeast False Creek** densified the most, mainly through high-rise construction. Active transport went up, but so did incomes. Diversity rose less than in the control area, and the neighbourhood had less green space (15.2% vs. 34.7%) and less subsidized housing. Taken together, these results suggest that EcoDensity-style planning works against several parts of sustainability.
- **Norquay** gained more medium-density housing but otherwise did not differ much from the control. The 2016 census came only three years after construction began, so the results for the asset-based approach are **inconclusive**. The paper suggests repeating the analysis with 2021 census data.

---

## What the notebook does

`Final_Project.ipynb` turns raw Statistics Canada census profiles into the comparison figures used in the paper.

1. **Load the data.** It reads the 2006 and 2016 Census Profile CSVs for the five census tracts in [`CensusData/`](CensusData). The two years have different file layouts, so each is parsed separately.
2. **Clean it.** `prune_db()` trims each profile to the characteristics used in the paper and keeps only the topic, characteristic and value columns.
3. **Combine census tracts into neighbourhoods.** Norquay and Kensington-Cedar Cottage each cover two tracts. Counts are **summed**, and percentages, averages and medians are combined as a **population-weighted mean**.
4. **Match variables across census years.** `get_stat()`, `get_stat_2006()` and `get_stat_2016()` look up the same measure in both years, even though the 2006 and 2016 censuses name their topics and characteristics differently, and return a tidy 2006-vs-2016 table.
5. **Plot each indicator.** One bar chart per indicator, comparing all three neighbourhoods:
   - Population and housing density
   - Dwelling type (single-detached, duplex, low-rise, high-rise, …)
   - Visible-minority composition
   - Commuting mode (private vehicle, public transit, walk/bike)
   - Median after-tax income (nominal in the notebook; the paper's figure converts it to 2021 dollars using CPI)
   - 2016-only measures: subsidized housing, housing suitability, shelter cost burden

### Sample output

**Population density (residents per km²), 2006 vs. 2016.** Southeast False Creek went from the least dense of the three neighbourhoods to the most dense, while Norquay and the control grew only modestly.

![Population density by neighbourhood, 2006 vs 2016](images/housing_density.png)

**Dwelling types, 2006 vs. 2016.** Southeast False Creek more than doubled its housing stock (+123%), almost entirely through apartments in buildings of five or more storeys (orange). Norquay (+19%) and Kensington-Cedar Cottage (+14%) grew modestly, and their mix of housing types barely changed.

![Dwelling type by neighbourhood, 2006 vs 2016](images/dwelling_types.png)

> [!NOTE]
> **Errata.** The PDF is the paper as submitted and has not been changed. It contains two errors, which the figures above correct:
>
> - **Figure 6** is labelled "Units per km²", and the text calls it housing units per square kilometre. It actually shows **residents** per km².
> - **Figure 7** overstates the 2006 dwelling totals for Kensington-Cedar Cottage and Southeast False Creek. In the notebook's dwelling-type cell, the 2006 percentages for those two neighbourhoods are converted to counts using Norquay's dwelling total. The actual 2006 totals are 3,735 and 3,465, not about 4,140. The share of each dwelling type is unaffected. As a result, the paper understates Southeast False Creek's growth (+123%, not +86%), and Kensington-Cedar Cottage grew modestly (+14%), not "little".
>
> **Neither error changes the paper's findings.** Southeast False Creek still densified by far the most, mainly through high-rise construction. Norquay still does not stand apart from the control neighbourhood, so the result for the asset-based approach remains inconclusive. The notebook is also left as submitted; the corrected figure was produced by re-running its code with each neighbourhood's own 2006 total.

---

## Repository layout

```
.
├── CensusData/                 # Statistics Canada Census Profiles, 2006 & 2016 (5 census tracts)
├── images/                     # README figures, re-plotted from the notebook's data
├── Final_Project.ipynb         # Data processing and plotting
└── Final Paper - ECON364A - ….pdf
```

## Running the notebook

Requires Python with `pandas`, `numpy`, `matplotlib` and Jupyter:

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook Final_Project.ipynb
```

> **Note:** The notebook was written in 2021 and uses `DataFrame.append`, which was removed in pandas 2.0. Run it with `pandas<2.0`, or replace those calls with `pd.concat`.

## Data sources

- Statistics Canada, *Census Profile, 2006 Census* (2007) and *Census Profile, 2016 Census* (2017)
- Statistics Canada, *Consumer Price Indexes for Canada, Monthly* (V41690973), used for the inflation adjustment
- Esri (2016), *Metro Vancouver Green Space*, ArcGIS, used for the green-space comparison in the paper

The full reference list is in the paper.
