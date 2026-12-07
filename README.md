# Qualitative Coding & Episode Matrix Validation Toolkit

![CI](https://github.com/ivyhongzhan/msc-qualitative-analysis-toolkit/actions/workflows/test.yml/badge.svg)

A zero-dependency **Python validation and descriptive-summary utility** for structured qualitative codebooks and episode/segment coding exports.

**Hong Zhan** · Independent Researcher ([ORCID: 0009-0002-1862-0913](https://orcid.org/0009-0002-1862-0913))

- **Companion empirical replication package (S1–S5 matrices)**: https://github.com/ivyhongzhan/university-policy-articulation-work
- **Project page**: https://ivyhongzhan.github.io/research/masters/

---

## Research context

This toolkit accompanies the empirical qualitative study ***Making University Policies Actionable Through Collaborative Articulation Work Among Chinese International Students*** (sole-author manuscript under review at *Proceedings of the ACM on Human-Computer Interaction*, CSCW).

Based on **15 semi-structured Mandarin interviews** (~60 minutes each, conducted between February and September 2023) with full-time Chinese students at one UK university (11 one-year master's students and 4 undergraduates), the empirical study analyzed **55 first-hand information episodes** and **13 secondhand cautionary accounts** in NVivo alongside a structured episode matrix.

- **Empirical study artifacts (de-identified matrices S1–S5)**—including the bilingual interview guide, the 15-participant overview (`P01`–`P15`), the full thematic coding framework (`Credibility`, `Personal applicability`, `Actionability`), the 55 first-hand episodes matrix, and the 13 cautionary accounts matrix—are archived in [`university-policy-articulation-work`](https://github.com/ivyhongzhan/university-policy-articulation-work).
- **This repository (`msc-qualitative-analysis-toolkit`)** provides a deterministic Python standard-library audit tool that validates structured codebook and episode/segment assignment CSVs against schema errors, duplicate assignments, unknown codes, conflicting source tags, and accidental raw-transcript columns, then outputs distinct interview/episode coverage tables and an accessible SVG summary chart. The bundled `examples/` directory uses a **synthetic illustration** modeled on the study's three primary code families (`Source_Allocation`, `Repair_Work`, `Peer_Articulation`) and source categories (`Xiaohongshu`, `Zhihu`, `Bilibili`, `Douyin`, `Weibo`, `WeChat`, `Reddit`, `TheStudentRoom`, `InstitutionalPortal`, `InstitutionalStaff`, `PeerNetwork`).

---

## Input schema

Two strict CSV tables for structured coding metadata (with no free-text transcript columns):

| File | Required columns | Meaning |
|---|---|---|
| `illustrative_codebook.csv` | `code_id,theme,definition` | Defines each code (`A1`–`C3`) and its parent code family (`Source_Allocation`, `Repair_Work`, `Peer_Articulation`) |
| `synthetic_coded_segments.csv` | `interview_id,segment_id,platform,code_id` | Assigns one code to one episode/segment within a pseudonymous interview |

The included synthetic illustration contains **4 synthetic interview IDs (`SYN01`–`SYN04`), 7 synthetic episodes (`EP01`–`EP02`), 12 code assignments, and 11 code definitions** mirroring the study's coding tree. For the real de-identified empirical matrices (`55` first-hand episodes across `P01`–`P15` and `13` cautionary accounts), see [`university-policy-articulation-work`](https://github.com/ivyhongzhan/university-policy-articulation-work).

---

## Run

Requires Python 3.10+; uses only the Python standard library (no external packages, API keys, or downloads).

```bash
python3 qualitative_audit.py \
  --codebook examples/illustrative_codebook.csv \
  --coding examples/synthetic_coded_segments.csv \
  --output examples/output \
  --label "Articulation work codebook (synthetic illustration)"
```

Generated files:

- `summary.json` and `summary.md` — distinct interview/segment denominators, input SHA-256 hashes, and interpretive boundaries.
- `themes.csv` and `codes.csv` — distinct interview and episode/segment coverage counts across `Source_Allocation`, `Repair_Work`, and `Peer_Articulation`.
- `platform_theme.csv` — source/channel tag × code-family matrix.
- `cooccurrence.csv` — segment-level code-family co-occurrences.
- `theme_coverage.svg` — self-contained accessible vector chart.

[View the generated illustrative chart](examples/output/theme_coverage.svg) · [Read the example summary](examples/output/summary.md)

![Synthetic theme coverage chart](examples/output/theme_coverage.svg)

### Test

```bash
python3 -m unittest discover -s tests -v
```

The test suite verifies distinct unit denominators, multi-code episodes, consistent source tags, unknown and duplicate codes, strict column validation (rejecting unexpected quotation/transcript columns), empty fields, restricted identifiers, output determinism, SVG escaping, and SHA-256 input provenance.

---

## Project layout

```text
qualitative_audit.py                  validation, unit counting, and report generation
examples/illustrative_codebook.csv    11 code definitions across Source_Allocation, Repair_Work, Peer_Articulation
examples/synthetic_coded_segments.csv synthetic episode annotations (no verbatim interview text)
examples/output/                      checked-in deterministic outputs from the synthetic illustration
tests/test_qualitative_audit.py       standard-library unittest suite
.github/workflows/test.yml            automated CI test and reproduction check
```

---

## Analytic specification and interpretive limits

- **Unit definitions.** `interview_id` identifies a pseudonymous narrator; `(interview_id, segment_id)` identifies a distinct coded episode or segment; `(interview_id, segment_id, code_id)` records a code assignment. Counts across these three levels are not interchangeable.
- **Code-family coverage.** Counts distinct interviews and segments associated with each code family. Multi-coded segments contribute to more than one family, so family totals are non-additive.
- **Quality controls.** Rejects mismatched headers, empty cells, duplicate assignments, undefined codes, conflicting source tags within the same segment, email-formatted IDs, and extra free-text columns.
- **Privacy boundary.** Token pattern checks verify ID formatting, not substantive de-identification. Keep raw interview recordings, full Mandarin transcripts, and identifiable group-chat logs out of public repositories.
