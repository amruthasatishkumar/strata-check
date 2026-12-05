# strata-check

Score your data on the six **STRATA** responsibilities before an AI agent or RAG system relies on it.

STRATA is a framework by Amrutha Satishkumar: six responsibilities behind every reliable AI answer. The framework, its questions and a printable scorecard live at [thedatagrill.com/strata](https://thedatagrill.com/strata). This tool automates the parts of that check that can be read from the data and its metadata. It does not replace answering the six questions for your own assistant and task.

| Responsibility | The question it asks | Checks in this release |
|---|---|---|
| **Sourced** | Which authority applies to this domain, tenant and time? | owner and system of record declared; duplicate entities |
| **Traceable** | Which inputs and transformations produced this artifact? | stable row IDs; declared lineage; chunk provenance |
| **Retrievable** | Did enough eligible evidence reach the consumer? | index coverage; chunk size |
| **Aligned** | Did the system use the intended business meaning? | column descriptions; numeric units; ambiguous names |
| **Timely** | Was the evidence valid and available within the task's tolerance? | freshness against a declared SLA |
| **Audited** | Can we detect, investigate and act on violations? | eval set present and recent; agent logs kept |

A low score shows where to look first, not what to fix first. Prioritize by consequence, exposure, evidence and dependencies, as the framework page explains.

## Quick start

```bash
pip install -e .
strata-check examples/strata.yaml -o scorecard.md
```

The example scores a synthetic student-enrolment table. In a notebook (including Microsoft Fabric), pass DataFrames directly:

```python
import strata_check as sc
cfg = sc.load("strata.yaml")
card = sc.run(cfg, tables={"enrolments": df})
print(sc.to_markdown(card))
```

Use `--fail-under 80` to fail a CI pipeline when data falls below a STRATA score.

## Microsoft Fabric Lakehouse

In a Fabric notebook with a Lakehouse attached, score every table in it with one call:

```python
%pip install "strata-check[fabric]"

import strata_check as sc
card = sc.run_lakehouse()                      # tables under /lakehouse/default/Tables
card = sc.run_lakehouse(config="strata.yaml")  # add declared owners, SLAs and lineage
print(sc.to_markdown(card))
```

The Lakehouse supplies what you would otherwise declare by hand:

- **Tables:** every Delta table, including `schema.table` in schema-enabled Lakehouses, sampled up to `max_rows` (default 100,000).
- **Column descriptions:** taken from Delta column comments (`ALTER TABLE ... ALTER COLUMN ... COMMENT '...'`). They feed the Aligned score.
- **Last write time:** taken from the Delta log. It drives the Timely score when no `updated_column` is declared.

Anything in your YAML wins over what is discovered.

For how each responsibility maps to Fabric features, see [Achieving STRATA using Microsoft Fabric](https://thedatagrill.com/strata/fabric). For a Lakehouse that isn't attached, pass `tables={"orders": "abfss://..."}` and `storage_options`. From the command line, run `strata-check --lakehouse /lakehouse/default [strata.yaml]`.

## Status

Early (v0.0.1). Planned: Purview metadata connector, retrieval recall on a question set, HTML report, and data-defect sensitivity tests via `agentdq`.

## Development

Requires Python 3.10 or later.

```bash
python -m pip install -e ".[dev,fabric]"
python -m pytest
```

GitHub Actions runs the tests on Python 3.10 and 3.12. Keep credentials and
private datasets out of the repository. The bundled example data is synthetic;
generated `scorecard.md` reports are ignored by Git.


## Licence

The code in this repository is MIT licensed. The STRATA framework, its questions and scorecard are by Amrutha Satishkumar and shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit and link to [thedatagrill.com/strata](https://thedatagrill.com/strata) when you reuse them.
