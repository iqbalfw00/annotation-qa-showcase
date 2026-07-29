# Recurring Error Pattern Report

Based on `REVIEW_LOG.md` (16 tasks reviewed). Per `RUBRIC.md` §4, a pattern requires at least two
unrelated failures with the same root cause.

---

## Pattern A: Header/date fields read from a wrong or assumed source instead of the visible label

**Occurrences:** Task 012 (month misread as "june" instead of "July"), Task 015 (year misread as
"2025" instead of "2026").

**Likely cause:** Both errors misstate a date field that is explicitly printed in the image header
("July 2026"), suggesting the answers were filled from general assumption or a template default
rather than read directly off the image.

**Recommendation:** Add a guideline reminder for date/header fields specifically: *"Always transcribe
date and header text exactly as rendered; do not infer 'likely' current date."* This is a cheap,
high-leverage fix because both instances would have been caught by one specific check.

---

## Pattern B: Unit or label suffix dropped or substituted (KB→MB, extension misidentified)

**Occurrences:** Task 002 (file size unit "KB" answered as "MB"), Task 013 (".pptx" extension
identified as "Word document" instead of PowerPoint).

**Likely cause:** Both suggest the numeric/visual value was read correctly but the accompanying
unit or file-type label was substituted with a more common default (MB is a more common size unit
than KB in casual use; Word is a more common file type reference than PowerPoint).

**Recommendation:** For any question involving units or file extensions, add an explicit
sub-instruction to re-check the unit/extension separately from the main value, since these two
are the most common substitution point observed here.

---

## Single-occurrence issues (not elevated to patterns per Rubric §4)

- Task 004: Genuine image ambiguity (two unlabeled totals) — this is a **question design** issue,
  not a Trainer error, and is addressed by clarifying the question template (see Task 005 for the
  corrected framing) rather than a training note.
- Task 006: Unusable image — infrastructure/pipeline issue (render failure), not a Trainer
  judgment error.
- Task 009: Miscount of list items — treated as an isolated attention lapse; would only become a
  pattern if repeated across further batches.

---

## Summary for Project Team

Of 6 `CORRECT` decisions, 4 cluster into two identifiable, fixable patterns (A and B) that affect
guideline clarity rather than Trainer competence. Addressing both with one short guideline addendum
each would likely reduce this error rate in the next batch without requiring re-training.
