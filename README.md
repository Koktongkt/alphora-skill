# Alphora

Alphora is a Hermes skill for screening US-listed value stocks through a two-stage funnel:

1. Quantitative screening
2. Mechanical and qualitative business-quality review

It intentionally stops before intrinsic-value modeling or final buy decisions. For deeper valuation work, run a separate research workflow after this shortlist stage.

## Contents

- `SKILL.md` — main skill definition and workflow
- `references/alphora-screening.md` — exact thresholds and scorecard used by the skill

## What it does

- Screens for cheap, liquid US stocks
- Applies Tier 1 quantitative filters
- Applies Tier 1.5 mechanical quality gates
- Applies Tier 2 business-quality review
- Produces a ranked shortlist with pass / flag / fail judgments

## What it does not do

- It does not build intrinsic value models.
- It does not issue final buy / sell decisions.
- It does not perform full thesis-level valuation.

## Notes

This repo is the standalone home for the `alphora` skill files.
