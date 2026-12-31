# GLOBALISE Ships and Shipping: Transformation Scripts

This repository contains a **selection** of the code used to build the *Ships and Shipping in the Dutch East India Company Records* dataset: the notebooks that convert source datasets into our data model and combine the results, together with many of the hand-checked tables they rely on. It is published to make the decisions behind the dataset publicly available.

> **Please note:** this repository is **not comprehensive** and does **not** contain a full pipeline to recreate the dataset. Much was checked and curated by hand, and input data is not included. See the dataset documentation on DataverseNL: [https://doi.org/10.34894/QYC3WM](https://doi.org/10.34894/QYC3WM).
>
> Rerunning the notebooks generates new random UUIDs (for example `label_id`), so they will not match the published dataset.

## About the dataset

The dataset describes ships and their voyages as recorded in sources on the Dutch East India Company (VOC). The term "ship" is used broadly, for watercraft in general.

- **Ships** are only very partially reconstructed: the same vessel is likely to appear several times, each time under its own identifier. This applies especially to the Muster Rolls, Bookkeeper-General and Monsoon Traders data.
- **Voyages** are linked, where possible, to Dutch-Asiatic Shipping (DAS) and the Bookkeeper-General Batavia.
- **Events** (building, wrecking, purchase, capture, hire) come from DAS, partly extracted from free-text remarks by keyword and then checked by hand.

### Source datasets

| Dataset | What it covers | Main limitations |
|---|---|---|
| [Dutch-Asiatic Shipping (DAS), Enriched](https://doi.org/10.34894/RJ7UEA) | Voyages between Europe and Asia; unique ships | No ships or voyages that stayed within Asia |
| [Dutch Ships in Asian Waters in the 17th Century](https://doi.org/10.34894/5HGTCD) (Leenstra & Parthesius) | Dutch ships active in Asia; unique ships | 17th century only; overlaps with DAS |
| [Bookkeeper-General Batavia](https://bgb.huygens.knaw.nl/) | 18th-century transports recorded in Batavia | Not all years; ships not linked across voyages |
| [Database Generale Zeemonsterrollen](https://dutchshipsandsailors.nl) | Yearly musters of the VOC's intra-Asian fleet | Yearly snapshots rather than voyages |
| [Monsoon Traders](https://doi.org/10.34894/SAENX2) (Knaap & Sutherland) | Private craft (incl. non-European) calling at 18th-century Makassar | One port; ships not linked across voyages |

## Repository structure

```
.
├── das/                    # Dutch-Asiatic Shipping
├── leenstra/               # Dutch Ships in Asian Waters
├── bgb/                    # Bookkeeper-General Batavia
├── gzm/                    # General Sea Muster Rolls
├── knaap_sutherland/       # Monsoon Traders
└── combine_sheets.ipynb    # Concatenates the per-source outputs into the dataset sheets
```

### DAS

| Notebook | Purpose |
|---|---|
| `das-transform` | Ships, ship names and ship types |
| `das-translocations` | Voyages (including legs split at the Cape or another stop) and voyage links |
| `events-das-01-creation-built` | Building and acquisition events from the *Built* information |
| `events-das-02-extract` | Keyword extraction of events from voyage particulars; the result was checked by hand (`preprocessed/`) |
| `events-das-03-locations` | Lists event locations, which were then matched to places by hand |
| `events-das-04-extracted-events-post-process` | Dates and places for the checked events |
| `events-das-05-combine-events` | Combines the events from steps 01 and 04 |

### Other sources

| Notebook | Key decisions |
|---|---|
| `leenstra/leenstra_places` | Fuzzy matching of place names, as candidates for manual checking |
| `leenstra/leenstra_transform` | Only ships without a DAS number; filtering of alternative names |
| `bgb/bgb_transform` | One ship per voyage not linked to DAS; handling of incomplete and impossible dates |
| `gzm/gzm-transform` | Excludes land muster rolls; splits entries naming several ships; derives voyages from June locations |
| `knaap_sutherland/knaap-sutherland-transform` | Ships are identical only if captain name and ethnicity, ship type, size, name and owner all match |

### Hand-curated files

Files ending in `manual_check`, or `checked`, `das/das_yard.csv` and the contents of `das/preprocessed/` record manual matching and checking.

## Usage

Run each notebook from its own folder. The input data is **not** included: obtain it from the sources above. Some file paths (such as `data/` and `reference/`) refer to the original working environment and need adapting.

## Citation

If you use the **dataset**, please cite the DataverseNL deposit:

> Nijman, Brecht, 2026, "GLOBALISE – Ships and Shipping in the Dutch East India Company Records", https://doi.org/10.34894/QYC3WM, DataverseNL, V1.

## License

The **code** in this repository is released under the [MIT License](LICENSE).

The **dataset** is not covered by this license. It is published on DataverseNL under CC-BY-4.0.

## Contact

This repository is maintained by the Huygens Institute Data Department.
