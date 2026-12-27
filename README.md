# Tashkent climate and Melbourne housing data

Two datasets for practising data inspection in Python. Start with the small [Tashkent CSV](tashkent_climet.csv) to compare years, or use [Melbourne housing](melb_data) to explore missing values and prices by suburb.

| File | Contents | First check |
| --- | --- | --- |
| [tashkent_climet.csv](tashkent_climet.csv) | 34 annual rows, 1991–2024 · 11 columns | Compare the last two rows before calculating a trend. |
| [melb_data](melb_data) | 12,211 rows · CSV without a file extension | The first column is an index. Check missing values before modelling. |
| [Kaggle_1-Amaliyot.h5](Kaggle_1-Amaliyot.h5) | HDF5 file from a practice exercise | The CSV examples below do not require this file. |

## Inspect the data

Run this from the repository root with Python and pandas.

```python
import pandas as pd

climate = pd.read_csv("tashkent_climet.csv").set_index("Year")
print(climate.loc[2023:2024])
print(climate.index[climate.duplicated(keep=False)].tolist())

housing = pd.read_csv("melb_data", index_col=0)
print(housing.isna().sum().sort_values(ascending=False).head())
print(housing.groupby("Suburb")["Price"].median().head())
```

## Data notes

The 2023 and 2024 climate records have identical values in every column except `Year`. Both are preserved. Check the original source before treating them as independent observations. The source, units and reuse terms are not documented here.

**O‘zbekcha** · Toshkent iqlimi jadvalida 2023 va 2024-yil ko‘rsatkichlari bir xil. Tahlil qilishdan oldin manbani tekshiring. Melbourne uy-joy jadvalini `pd.read_csv("melb_data", index_col=0)` bilan oching.
