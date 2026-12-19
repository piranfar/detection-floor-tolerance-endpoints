# Measurement limits constrain rifampicin tolerance classification in clinical *Mycobacterium tuberculosis* isolates

Can a recorded survival fraction distinguish between tolerance categories?
At the lower reporting limit, more than one category may be compatible with
the same observation. An ambiguous label is not necessarily an incorrect one.

This study combines a clinical reanalysis with a prospective comparison in
*Escherichia coli*. Five published datasets illustrate distinct measurement
questions. They are not a systematic sample for estimating prevalence.

## Version 2.5

The [analysis snapshot](https://github.com/piranfar/detection-floor-tolerance-endpoints/tree/e2eb539e9d02dd3397a29a540875cc01837b5675)
contains the original analysis code and output tables. Version 2.5 updates
the documentation and citation metadata, not the models or estimates.
See the [table crosswalk](REPORTING.md) for the revised supplement.

## Layout

```
docs/           working documents 12 to 18
src/            the analysis
results/        every table, figure and receipt it produces
data/           the deposits, shared with version one
version_one/    the first paper, complete and frozen
```

The revised manuscript and journal correspondence are not part of this
repository. The original output identifiers remain unchanged. Table and
figure numbers in older documentation refer to the earlier manuscript.

Two papers live here. This one is at the root; the earlier simulation study is
in `version_one/`, self-contained, with its own copy of the modules the two once
shared so that work here cannot retroactively alter what it reported. They share
`data/` and nothing else.

## Original analysis environment

```bash
pip install -r requirements.txt
python run_all.py
```

The receipts in `results/receipts/` record software versions. The original
manuscript checks use earlier display numbers and may require files not
distributed here. They do not validate the revised Word documents.

```bash
python -m src.audit_claims
```

That check exists because numbers drift. Several in this project did, and were
caught by it rather than by rereading.

## What each stage does

| stage | question |
|---|---|
| exp22 | What does a published tolerance classification actually track? |
| exp23 | How often does the faster-killed flask disappear later, and why? |
| exp17 | Six laboratories, one protocol: does a rate travel where a duration does not? |
| exp16 | Do MIC and the minimum duration for killing move together in 217 clinical isolates? |
| exp20 | What does the choice of endpoint do to a 32-fold dose range? |
| exp21 | Is the concentration slope the same early and late? |
| exp18 | Do published pharmacodynamic constants transfer to a slow grower? (supplementary) |
| exp19 | What does a nominal concentration actually deliver once the evolved MIC is known? (supplementary) |

`results/README.md` maps every output to the script that writes it and the
script or manuscript section that uses it.

## Data

The five published deposits are distinct from the prospective observations
reported in the accompanying supporting data. `data/raw/SOURCES.json` records each external
source with its licence and whether its bytes may be redistributed; several are
free to read but not to redistribute, and are registered by URL only.
`src/fetch_external_data.py` retrieves what publishers serve openly.

## Citing this work

Use `CITATION.cff` for this repository version and cite the original depositors
for third-party data. The earlier preprint has a different title:

Piranfar V. Rifampicin tolerance classification is bounded by assay detection floor among clinical *Mycobacterium tuberculosis* isolates [preprint]. SSRN; 2026. doi:[10.2139/ssrn.7533152](https://doi.org/10.2139/ssrn.7533152).

## Licence

Three kinds of material, licensed separately, with the full terms in `LICENSE`:

| what | where | licence |
|---|---|---|
| code | `src/`, `run_all.py`, `version_one/src/` | MIT |
| manuscripts, figures, tables, results | `docs/`, `results/` (and `manuscript/`, once restored) | CC BY 4.0 |
| third-party data | `data/` | each depositor's own licence |

CC BY 4.0 rather than a NonCommercial or NoDerivatives variant, deliberately: a
paper arguing that published tolerance calls should be recomputable against their
own assay floor cannot licence its own material in a way that stops anyone doing
it.

The five deposits reanalysed here are all CC BY 4.0 and are attributed to their
depositors in the manuscript and in `data/raw/SOURCES.json`. Third-party material
that may **not** be redistributed — CC BY-NC-ND, subscription, or carrying no
open licence — is excluded from this repository by `.gitignore`, with its
provenance and fetch route kept so the work stays reproducible by anyone who
obtains it from the original deposit. `SOURCES.json` marks each such entry
`"redistributable": false`.
