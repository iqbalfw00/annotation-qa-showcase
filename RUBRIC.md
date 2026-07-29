# QC Review Rubric — Image-Based Q&A Annotation

**Project:** Annotation QA Showcase
**Author:** Iqbal Fanosa Wiotama
**Purpose:** A self-built simulation of the review workflow used in AI data-annotation QC roles
(e.g. reviewing Trainer-submitted "golden" answers against source images). This rubric defines
the criteria a reviewer applies consistently across every task, before looking at any individual case.

---

## 1. Task Structure

Each task consists of three parts:
1. A **question** about a screenshot (e.g. "What is the name of the file selected in the sidebar?")
2. The **source image** (a screenshot)
3. A **golden answer** submitted by a Trainer, which the QC reviewer must verify

## 2. Review Categories

Every task must be assigned exactly one of the following four labels:

| Label | Definition |
|---|---|
| **APPROVE** | The golden answer is fully correct, unambiguous, and directly supported by visible content in the image. |
| **CORRECT** | The golden answer is wrong or incomplete, but the correct answer *can* be determined from the image. Reviewer provides the fix. |
| **FLAG_AMBIGUOUS** | The question or image allows more than one reasonable answer (e.g. two file names are equally plausible, text is partially obscured). Escalate rather than guess. |
| **FLAG_UNUSABLE** | The image is illegible, cropped, corrupted, or otherwise insufficient to answer the question at all. |

## 3. Decision Rules (applied in this order)

1. **Can the answer be read directly and unambiguously from the image?**
   If no → check whether it's an image-quality problem (→ `FLAG_UNUSABLE`) or a genuine ambiguity
   in what's being asked (→ `FLAG_AMBIGUOUS`).
2. **Does the golden answer match exactly what's visible?**
   Case and minor formatting differences (e.g. "Excel" vs "excel") do not count as errors unless
   the rubric for that project explicitly requires exact-case matching. Substantive differences
   (wrong file, wrong value, wrong object named) are errors.
3. **Is the golden answer plausible but not verifiable from this specific image?**
   Treat as an error, not an approval — an answer must be provable from the given evidence, not just
   externally plausible.
4. Never mark `APPROVE` and note an unresolved doubt in the same review. If in doubt, downgrade to
   `FLAG_AMBIGUOUS` rather than approve on assumption.

## 4. What Counts as a "Recurring Error Pattern"

A pattern is logged (see `PATTERN_REPORT.md`) when **two or more** unrelated tasks fail for the
same underlying reason — e.g. Trainers consistently misreading a specific UI element, or a
question template that's structurally ambiguous. Single one-off mistakes are corrected but not
elevated to a pattern.

## 5. Reviewer Notes Standard

Every non-APPROVE decision must include a one-sentence justification referencing the specific
visual evidence used (e.g. "Sidebar shows 'Q3_Report_Final.xlsx', not 'Q3_Report.xlsx' as submitted"),
not a general statement like "answer is wrong."
