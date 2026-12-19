# Revised supplement and source files

Version 2.5 documents the revised presentation of the analyses at commit `e2eb539e9d02dd3397a29a540875cc01837b5675`. Output names in that snapshot are unchanged. The paths below refer to the accompanying `Supporting_Data.zip`, not to paths in the Git working tree. `Index.csv` lists the archive contents. The T numbers are source identifiers, not supplementary table numbers.

| Display | Subject | Selected archive sources |
|---|---|---|
| S1 and Figure S2 | Screening and analysis populations | `D1/screen.csv`, `D1/T01.csv`, `D1/T03.csv`, `D1/T17.csv` |
| S2 | Recorded labels | `D3/T02.csv` |
| S3 | Documentation of reporting limits | `D1/T12.csv`, `D1/T15.csv` |
| S4 | Sensitivity analyses | `D3/T13.csv`, `D3/T14.csv` |
| S5 and Figure S3 | Prospective observations | `D3/plate_records.csv`, `D3/T09.csv`, `D3/T10.csv` |
| S6 | Dependence and uncertainty | `D3/T06.csv` |
| S7 | External comparisons | `D3/T05.csv`, `D3/T07.csv` |
| S8 | Exploratory associations | `D3/T04.csv`, `D3/T24.csv`, `D3/ordinal_comparison.csv` |
| S9 | Classification uncertainty | `D3/T11.csv` |

## Population and provenance notes

- The 78 candidate records include duplicates and records not inspected. The 45 coverage assessments represent 41 distinct records after removal of four duplicates. One is the prospective study. The five illustrative public datasets are not a final screening stage. `results/tables/exp45_screen_studies.csv` records the dispositions by study ID.
- The clinical range analysis included 217 records for the 15-day recovery panel and 210 for the 60-day panel. Seven lacked both the starting value and endpoint record in the latter panel. Label eligibility is a separate branch, not a further exclusion from the range analysis. See `results/tables/exp37_analysis_flow.csv`.
- The 216 prospective readings are repeated observations, not independent cultures. S5 distinguishes the shared and separate baseline comparisons.
- The two estimates in `D3/ordinal_comparison.csv` come from `results/tables/exp30_ordinal_associations.csv` and use the same 202 records. The adjusted comparison is exploratory and outside the original multiple-testing family.

The source licences and attribution belong to the original deposits. See `data/raw/SOURCES.json` for the source register.
