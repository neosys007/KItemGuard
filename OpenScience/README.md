# KItemGuard Anonymous OIBench++ Open Science Data

This directory contains the minimum non-sensitive OIBench++ material prepared
for double-blind review.  It is intentionally limited to benchmark data and
benchmark interpretation metadata.  It does not include the analyzer,
evaluation scripts, custom baselines, discovery ledgers, patch e-mails, or
upstream links.

## Contents

- `data/controlled_variants.jsonl`: 95 controlled OIBench++ variants.  These
  rows test proof-shape coverage and false-positive controls.  They are
  synthetic benchmark cases, not Linux community-confirmed bugs.
- `data/controlled_fixtures/*.c`: fixture-only C inputs for the 95 controlled
  variants.  They are static-analysis inputs and are not Linux build targets.
- `data/semantic_cells.json`: 20 semantic proof-shape cells, formed by five
  contract families and four benchmark roles.
- `data/public_fix_descriptors.jsonl`: 20 redacted public-fix descriptors.  The
  rows preserve the semantic obligation shape but remove exact commits, source
  paths, function names, line numbers, patch hunks, links, message identifiers,
  and patch titles.
- `schemas/oibenchpp_public_schema.json`: public schema and withheld-field list.
- `validation.json`: count checks and redaction checks for the files in this
  directory.
- `ANONYMITY.md`: double-blind redaction policy for public-fix descriptors.

## Boundary

This directory only supports inspection of OIBench++ benchmark composition and
semantic coverage.  It does not support full reproduction of the KItemGuard
analyzer, SOTA comparisons, full-source scans, discovery results, or community
confirmation claims.  Analyzer code, evaluation scripts, custom CodeQL baseline,
fully linked public-fix ledgers, and patch materials are withheld during
double-blind review pending patent filing and institutional technology-transfer
review.

## What This Package Can Support

- Inspecting whether OIBench++ covers the advertised obligation families and
  proof-shape roles.
- Checking that controlled safe negatives, positives, and model-gap rows are
  separated.
- Inspecting the semantic diversity of the 20 redacted public-fix descriptors.

## What This Package Must Not Be Used To Claim

- It does not prove new Linux bugs.
- It does not provide dynamic validation.
- It does not identify upstream patches or their authors during review.
- It does not allow full analyzer reproduction because analyzer code and
  evaluation scripts are intentionally withheld for the review period.
- It does not include discovery-track candidate ledgers.
