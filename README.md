# Annotation QA Showcase

A self-built simulation of the review workflow used in AI data-annotation / QC roles (reviewing
Trainer-submitted "golden" answers against source images, using a fixed rubric).

I built this to demonstrate the specific skill these roles require \u2014 applying a written rubric
consistently, catching errors, distinguishing genuine mistakes from ambiguous source material, and
reporting recurring patterns \u2014 rather than just describing the skill in a CV.

## Contents

| File | What it shows |
|---|---|
| [`RUBRIC.md`](./RUBRIC.md) | The review criteria defined *before* looking at any individual case \u2014 decision categories, rule order, and reporting standard. |
| [`REVIEW_LOG.md`](./REVIEW_LOG.md) | 16 sample review tasks, each with a source image, a submitted answer, a decision, and a one-sentence evidence-based justification. |
| [`PATTERN_REPORT.md`](./PATTERN_REPORT.md) | Analysis of the review log to identify recurring error patterns vs. one-off mistakes, with a recommendation for each pattern. |
| [`/samples`](./samples) | Four mock screenshots (file explorer, spreadsheet, document viewer, calendar) used as source images in the review log. |

## Why this structure

Real annotation QC work isn't just "spot the wrong answer" \u2014 it's:
1. Defining consistent criteria up front (`RUBRIC.md`)
2. Applying them the same way across every case, with visible reasoning (`REVIEW_LOG.md`)
3. Rolling individual reviews up into actionable feedback for the team (`PATTERN_REPORT.md`)

This repo is deliberately small and self-contained \u2014 the goal is to show the *process*, not to
build a large dataset.

## About me

Iqbal Fanosa Wiotama \u2014 B.Eng. Informatics Engineering, Universitas Sriwijaya. Background in
large-scale data verification (Perum BULOG national food assistance program) and data management
(PT Telkom Indonesia internship). Open to remote data quality control / annotation work.

[LinkedIn](#) \u00b7 [Email](mailto:iqbalfw00@gmail.com)
