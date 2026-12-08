# No Gym Needed

A data-driven comparison of Pittsburgh neighborhoods for free outdoor activity using public stairs, sports courts, and playgrounds.

## Author and project details
- Author: Seneca Barton
- Pitt email: SEB362@pitt.edu
- Canvas group number: pending professor response
- All analysis notebooks below belong to Seneca Barton. No additional contributors are claimed.

## Main result
**Squirrel Hill South** ranks first with **67.53/100** under equal weights. **South Side Slopes** is second with **60.52/100**. South Side Slopes leads the stairs category.

## Files
| File | Purpose | Author |
|---|---|---|
| `Final_Report.ipynb` | Combined report, cleaning, three metrics, visualizations, overall ranking, sensitivity checks, and conclusion | Seneca Barton |
| `Seneca_Stairs.ipynb` | Individual stairs analysis | Seneca Barton |
| `Seneca_Courts.ipynb` | Individual sports-court analysis | Seneca Barton |
| `Seneca_Playgrounds.ipynb` | Individual playground analysis | Seneca Barton |
| `data/` | Three raw CSV files and `SOURCES.json` with provenance and checksums | Source: City of Pittsburgh / WPRDC |
| `results/` | Full combined rankings and weight comparison CSVs | Seneca Barton |
| `figures/` | Charts also embedded in the notebooks | Seneca Barton |

## Datasets and attribution
1. **[City of Pittsburgh Steps](https://data.wprdc.org/dataset/city-steps)** — uploaded lab snapshot, 879 raw stairway records. Submetric: sum of individual known step counts. No current download is needed.
2. **[City of Pittsburgh Courts and Rinks](https://data.wprdc.org/dataset/city-of-pittsburgh-courts)** — 246 raw records. Submetric: basketball, tennis, pickleball, and volleyball records marked active. Other types and unknown activity statuses are excluded from the main score.
3. **[City of Pittsburgh Playgrounds](https://data.wprdc.org/dataset/playgrounds)** — 125 raw records. Submetric: number of distinct playground records; used for children's active play.

All three datasets are published by the City of Pittsburgh through the Western Pennsylvania Regional Data Center and their source pages list Creative Commons Attribution. Exact download links and raw-file SHA-256 checksums are in `data/SOURCES.json`. Courts and playgrounds were downloaded December 4, 2026 (America/New_York). Their publisher warns that the feeds have not updated since 2021. These are historical inventories, not a current access audit.

## Scoring
For each category, divide the neighborhood total by the highest neighborhood total, then multiply by 100. Overall score is the average of the three category scores. Equal weights are a subjective choice. Playgrounds make this a comparison of opportunities for different ages, not just adult workouts.

Missing neighborhood labels and Mount Oliver Borough records are excluded; the city neighborhood Mt. Oliver is retained. Resources are deduplicated by ID. Neighborhoods listed in at least one cleaned inventory are compared; this is not a complete list of every Pittsburgh neighborhood. No listed record means zero under an inventory assumption. Existing stair records with all measurements missing keep an unknown total and are excluded from the combined score.

## Run the project
1. Download and unzip the project.
2. Upload the project folder to JupyterHub, keeping the folder structure intact.
3. Open `Final_Report.ipynb` from the main project folder.
4. Select **Run > Run All Cells** with a Python 3 kernel.

Dependencies: pandas and matplotlib. These are commonly included in the class JupyterHub environment. `requirements.txt` lists the two dependencies for another environment. No network calls, absolute machine paths, or additional downloads are needed to run the notebooks. Saved outputs are already visible on GitHub.