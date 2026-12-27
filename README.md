# Simpson’s paradox in a CSV: the Palmer penguins, group by group

Across 342 penguins, a deeper bill goes with a **lower** body mass. Within each of the three species, it goes with a **higher** one. This repository holds the CSV, the expected correlations, a short Python check and the steps to find the reversal with FLORN.

[Interactive demo in English](https://florn.ai/demo/penguins?lang=en) · [Version française](https://florn.ai/fr/demo/manchots) · [Wersja polska](https://florn.ai/pl/demo/pingwiny) · [Watch the walkthrough](https://www.youtube.com/watch?v=uyEkZUap_GU)

## Check it in Python

```python
import pandas as pd

cols = ["bill_depth_mm", "body_mass_g"]
df = pd.read_csv("penguins.csv").dropna(subset=cols)

def spearman(g):
    ranks = g[cols].rank()
    return ranks[cols[0]].corr(ranks[cols[1]])

print("all", len(df), round(spearman(df), 6))
for species, g in df.groupby("species"):
    print(species, len(g), round(spearman(g), 6))
```

## Run it in FLORN

1. Open [`penguins.csv`](penguins.csv) and select **Download raw file**. Upload the CSV as it is.
2. Open [New analysis in FLORN](https://florn.ai/analyze?lang=en), sign in if prompted, and select the CSV under **File to analyze**. Leave **Compare with my previous analyses** unchecked to explore the file on its own.
3. Select **Submit a new analysis**. When the report is ready, look for the relationship between bill depth and body mass, then compare the reported results with the reference below. An open-ended investigation can explore other relationships in the same file.

## Reference results

The CSV has 344 rows. The calculation uses the 342 birds with both `bill_depth_mm` and `body_mass_g` present. Spearman’s correlation is the Pearson correlation of the two rank columns, using average ranks for ties. Rank the measurements once for all birds and again within each group defined by `species`.

| Group | Birds | Spearman’s ρ |
| --- | ---: | ---: |
| All species | 342 | −0.432372 |
| Adélie (`Adelie`) | 151 | +0.595826 |
| Chinstrap | 68 | +0.579150 |
| Gentoo | 123 | +0.755454 |

In this sample, deeper bills tend to go with lower body mass across all birds and with higher body mass within each of the three species. The interactive demo shows both views of the same data. A reversal describes the data. It does not say what causes what.

For a second example with 8,000 simulated hospital admissions and five severity groups, see [How to detect Simpson’s paradox in a CSV](https://florn.ai/use-cases/simpsons-paradox-hospital-example).

## Source

The CSV is the same file used in the FLORN demo. The measurements were collected by Kristen Gorman and Palmer Station LTER. The simplified dataset is distributed by Allison Horst, Alison Hill and Kristen Gorman under CC0. [Palmer Penguins data and citation](https://allisonhorst.github.io/palmerpenguins/)

## License

The walkthrough and reference results by FLORN are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see `LICENSE`. Please credit FLORN (H INNOV LLC), https://florn.ai. `penguins.csv` is not FLORN’s work and remains under CC0, as stated above.
