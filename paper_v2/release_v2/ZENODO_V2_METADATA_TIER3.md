# Zenodo New Version (v2.0.0) & arXiv Replacement (`2609.38492v2`) Metadata Kit

- **Zenodo Concept DOI (Always Latest):** `10.5281/zenodo.23045503` (Previous v1: `10.5281/zenodo.23045504`)
- **arXiv Preprint:** `arXiv:2609.38492` (Replacement -> `2609.38492v2`)
- **Version:** `2.0.0` (Codebase Release `v0.2.0` — Revised Archival Edition)
- **Publication Date:** `2026-12-09`
- **License:** `CC-BY-4.0`

## Upload Files & SHA-256 Checksums

1. `Machine_Checked_Computational_Group_Theory_Lean4_GAP_v2.pdf` (`111,494` bytes)
   - SHA-256: `7a0147b39891b1bc81285ea56e5287320174278f57f3b8d9158bdbbe1070b36c`
2. `zenodo_bundle_gap_lean4_v2.0.0.zip` (`158,099` bytes)
   - SHA-256: `239c0b4dd587572edf90e6d8633b70a1062a980ed89fae4ffe5793af03d5d2a9`
3. *(For arXiv `2609.38492v2` Replacement)* `arxiv_2609_38492v2_source.tar.gz` (`9,844` bytes)
   - SHA-256: `7e025978129bf3c55eb678443e364863ef7a23474b071e1f83a2e2e1a9864cd0`

## Tier-3 Online Form Metadata (`WERR-STD-2026-REV4.1` — ASCII, No High Schools, Short Company Name)

- **Title:** `Machine-Checked Computational Group Theory in Lean 4: Operational Schreier-Sims Stabilizer Chains, BSGS Sifting, and Backtrack Ordered Partitions`
- **Creators (Exact Order & Affiliations):**
  1. `Dagli, Volkan` | ORCID: `0009-0000-1587-8703` | Affiliations: `Anadolu University`, `ITouch Systems`
  2. `Dagli, Zerrin` | ORCID: `0000-0001-9490-6425` | Affiliation: `Mersin University` *(fixes v1 Turkish `Mersin Üniversitesi`)*
  3. `Dagli, Daghan` | ORCID: `0009-0003-2492-8313` | Affiliation: `Toros University`
- **Keywords:** `Computational Group Theory`, `Lean 4`, `Mathlib`, `Schreier-Sims Algorithm`, `BSGS Sifting`, `Ordered Partitions`, `Formal Verification`, `Interactive Theorem Proving`, `GAP System`
- **Related Identifiers:**
  - `https://github.com/pCwOrM/gap-lean4-port` (`isSupplementedBy`, `software`)
  - `arXiv:2609.38492` (`isIdenticalTo`, `publication-preprint`)
  - `10.5281/zenodo.24448459` (`isContinuedBy`, `publication-preprint` — Phase 3 v0.3.0)
  - `https://github.com/gap-system/gap/discussions/6613` (`isCitedBy`, `other`)
  - `https://github.com/gap-system/gap/discussions/6624` (`isCitedBy`, `other`)

## Zenodo v2.0.0 Description (Plain / HTML Ready)

> **gap-lean4-port (Version 2.0.0 / Codebase Release v0.2.0): Formally Machine-Checked Computational Group Theory in Lean 4 and Mathlib**
>
> Revised archival edition (v2.0.0) of the Phase 1–2 `gap-lean4-port` formalization, synchronized verbatim against the live Lean 4 (`v4.28.0`) and Mathlib (`v4.28.0`) repository (`https://github.com/pCwOrM/gap-lean4-port`).
>
> **Summary of v2.0.0 Updates (over v1 / Zenodo 23045504):**
> - Exact code and toolchain parity (`leanprover/lean4:v4.28.0` / Mathlib `v4.28.0`, verbatim Lean 4 structures `ZModnZObj`, `StabLevel`, `OrderedPartition`, `ZmodnZepsObj`, `GapPerm`).
> - Full 6-module theorem audit: **100 machine-checked theorems with zero `sorry` and zero custom axioms** (41 across the four GAP library modules `Stbc` 17, `Zmodnz` 17, `Partitio` 6, `Zmodnze` 1; 21 in `Permutation.lean`; 38 in `Atlas.lean` covering all 26 sporadic simple group factorizations).
> - Verified bibliography (including Leon 1991 *Journal of Symbolic Computation*, DOI `10.1016/S0747-7171(08)80103-4`, Conway et al. 1985 *ATLAS of Finite Groups*, and Phase 3 companion release `10.5281/zenodo.24448459`).
> - Standardized metadata (`WERR-STD-2026-REV4.1`), explicit `Limitations & Scope`, `Data, Code & Proof Availability`, `Declaration of Competing Interests`, and `CRediT Author Statement`.

## arXiv `2609.38492v2` Replacement Comment

`v2: 5 pages, full LaTeX source; exact code/toolchain parity (Lean v4.28.0 / Mathlib v4.28.0), full 6-module audit (100 verified theorems, 0 sorry), verified bibliography (Leon 1991, Conway et al. 1985, Phase 3 Zenodo 10.5281/zenodo.24448459), and standardized provenance sections.`
