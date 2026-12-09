# Qualitative Coding & Episode Matrix Validation Toolkit

![CI](https://github.com/ivyhongzhan/msc-qualitative-analysis-toolkit/actions/workflows/test.yml/badge.svg)

Python utility for checking qualitative codebooks and episode coding matrices, using only the Python standard library.

**Hong Zhan** ([ORCID: 0009-0002-1862-0913](https://orcid.org/0009-0002-1862-0913))

- **Empirical study materials (S1 to S5)**: https://github.com/ivyhongzhan/university-policy-articulation-work
- **Project page**: https://ivyhongzhan.github.io/research/masters/

## Overview

This toolkit accompanies *Making Information Actionable Across Platforms, Institutions, and Peer Networks: Articulation Work Among Chinese International Students* (under review at *PACM HCI / CSCW*). Deidentified empirical materials from the 15 Mandarin interviews (55 firsthand episodes and 13 cautionary accounts) are archived in [`university-policy-articulation-work`](https://github.com/ivyhongzhan/university-policy-articulation-work).

`qualitative_audit.py` checks codebook and segment assignment CSVs for schema consistency, duplicate assignments, undefined codes, conflicting source tags, and unexpected transcript text columns, then writes interview and segment coverage tables along with an SVG chart. The `examples/` folder includes a small sample dataset modeled on the three code families (`Source_Allocation`, `Repair_Work`, and `Peer_Articulation`).

## Input files

| File | Columns | Purpose |
|---|---|---|
| `illustrative_codebook.csv` | `code_id,theme,definition` | Code definitions (`A1` to `C3`) and parent code families |
| `synthetic_coded_segments.csv` | `interview_id,segment_id,platform,code_id` | Code assignments per episode or segment |

## Usage

Requires Python 3.10+.

```bash
python3 qualitative_audit.py \
  --codebook examples/illustrative_codebook.csv \
  --coding examples/synthetic_coded_segments.csv \
  --output examples/output \
  --label "Articulation work codebook (sample)"
```

Outputs written to `examples/output/`:

- `summary.json` and `summary.md`: Interview and segment denominators and input SHA256 hashes.
- `themes.csv` and `codes.csv`: Distinct interview and segment counts per code family and code.
- `platform_theme.csv`: Source tag by code family counts.
- `cooccurrence.csv`: Pairs of code families appearing on the same segment.
- `theme_coverage.svg`: Coverage bar chart.

![Sample theme coverage chart](examples/output/theme_coverage.svg)

## Unit tests

```bash
python3 -m unittest discover -s tests -v
```
