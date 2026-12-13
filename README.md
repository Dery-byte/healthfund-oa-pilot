# Ghana health research funding in OpenAlex: a pilot

A reproducible pilot that measures how Ghana's health research is funded, using open metadata from [OpenAlex](https://openalex.org), and audits where that funding metadata is incomplete.

Built by **Emmanuel Derry** (Ph.D. student, Computer Science, University of Cape Coast, Ghana) as groundwork for the OpenAlex call for proposals *Global landscape analysis of health research funding*.

## Key results (Ghana, 2015–2025)

| Measure | Result |
|---|---|
| Ghana-affiliated health works (Health Sciences domain) | 21,059 |
| Share linked to any funder | 20.7% |
| Share of funder links going to Ghanaian funders | 1.4% |
| Awards in OpenAlex with a Ghanaian recipient | 153 |

The only Ghanaian funders linked to health works are four universities (University of Ghana, Noguchi Memorial Institute, KNUST, University of Health and Allied Sciences). No ministry or national health agency appears.

## Data-quality findings

1. **Grant-to-output linkage:** 97% of awards with a Ghanaian recipient link to no output.
2. **Narrow award sources:** 93% of those awards come from two feeds: IDRC via IATI (88) and US federal subawards (55).
3. **Domestic awards invisible by country:** Ghanaian funders hold 215 awards in OpenAlex, yet none appears among awards to Ghanaian recipients, because recipient country is missing.
4. **Classification:** 23 of 58 awards with health terms in their titles fall outside the Health Sciences domain.
5. **Funder structure:** the European Commission and six European Research Council or Horizon records carry no country (405 linked works). The ERC is split across five records and NIH across its institutes, so funder totals need a roll-up. One duplicate funder was found (Danmarks Frie Forskningsfond, two IDs).

All figures come from the OpenAlex API as queried on 13 December 2026. OpenAlex funding metadata is being actively expanded, so rerunning the notebook will give updated numbers.

## Repository contents

```
openalex_ghana_health_funding_pilot.ipynb   the full pipeline
outputs/
  1_volume_by_year.csv, 1_volume.png        health works and funder-linked share per year
  2_funders.csv, 2_funders.png              funders of Ghana health works, with country and origin
  3_awards.csv                              awards with a Ghanaian recipient
  4_dq_*.csv                                one file per data-quality check
  5_domestic_funders.csv                    Ghanaian funders registered in OpenAlex
  summary.json                              headline numbers
```

## How to run

1. Open the notebook in Kaggle, Google Colab or Jupyter (Python 3, with `requests`, `pandas` and `matplotlib`).
2. Optional: set an `OPENALEX_API_KEY` environment variable.
3. Edit the first cell to change the country (`COUNTRY = "ng"`, `"ke"`, …) or the year range.
4. Run all cells. Outputs are written to `outputs/` and zipped for download in the last cell. A full run takes a few minutes and about 40 API calls.

## Method notes and limitations

- Health research is defined here as works whose primary topic is in the OpenAlex Health Sciences domain. This is a simple baseline; finding 4 shows why the full project uses a dedicated health research classification instead.
- Funder groupings use the top 200 funders returned by the API, which cover the large majority of funder links.
- "Not linked to a funder" means no funder is recorded in OpenAlex. It does not mean the research was unfunded.
- Some API field names for awards are still changing, so the notebook tries alternative names and prints which one it used.

## Licence

Code: MIT. Derived data in `outputs/`: CC0, consistent with OpenAlex data.

## Contact

Emmanuel Derry · emmanuel.derry@stu.ucc.edu.gh · [github.com/Dery-byte](https://github.com/Dery-byte)
