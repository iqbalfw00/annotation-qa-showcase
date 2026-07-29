# Sample Review Log

Self-built practice set applying `RUBRIC.md` to a batch of 16 simulated Trainer submissions.
Four representative source images are included in `/samples`; the remaining tasks describe the
same image types encountered in different question framings, which is the realistic pattern in
production annotation batches (one image, several questions).

---

### Task 001
- **Image:** `sample_01_clean.png` (File Explorer)
- **Question:** "What is the name of the file currently selected in the sidebar?"
- **Golden answer (submitted):** "Q3_Report_Final.xlsx"
- **Decision:** `APPROVE`
- **Note:** Matches the highlighted sidebar item and the "Selected file details" panel exactly.

### Task 002
- **Image:** `sample_01_clean.png`
- **Question:** "How large is the selected file?"
- **Golden answer (submitted):** "245 MB"
- **Decision:** `CORRECT`
- **Note:** Details panel shows "Size: 245 KB", not MB. Unit error — corrected to 245 KB.

### Task 003
- **Image:** `sample_01_clean.png`
- **Question:** "When was the file last modified?"
- **Golden answer (submitted):** "18 July 2026"
- **Decision:** `APPROVE`
- **Note:** Matches "Modified: 2026-07-18"; date reformatting is not an error per Rubric §3.

### Task 004
- **Image:** `sample_02_ambiguous.png` (Spreadsheet)
- **Question:** "What is the total budget shown?"
- **Golden answer (submitted):** "12,500,000"
- **Decision:** `FLAG_AMBIGUOUS`
- **Note:** Two totals are visible (Q2: 12,500,000 / Q3: 12,050,000) with no indication which
  period the question refers to. Answer is plausible but not uniquely determinable — escalated
  rather than approved on assumption, per Rubric §3 rule 4.

### Task 005
- **Image:** `sample_02_ambiguous.png`
- **Question:** "What is the Q3 total shown in the spreadsheet?"
- **Golden answer (submitted):** "12,050,000"
- **Decision:** `APPROVE`
- **Note:** Same image as Task 004, but this question is specific to Q3 and removes the ambiguity —
  demonstrates that the fix for an ambiguous *pattern* is usually a clearer question template, not
  a rejected image.

### Task 006
- **Image:** `sample_03_unusable.png` (Document Viewer)
- **Question:** "What is the title of the document shown?"
- **Golden answer (submitted):** "Untitled Document"
- **Decision:** `FLAG_UNUSABLE`
- **Note:** Render failed; no legible content exists to verify any answer against, including the
  submitted one. Flagging for image replacement rather than approving a guess.

### Task 007
- **Image:** `sample_04_correction_needed.png` (Calendar)
- **Question:** "What time does the 'Team Sync' event start?"
- **Golden answer (submitted):** "10:30"
- **Decision:** `CORRECT`
- **Note:** Event block reads "10:00 - 10:30" — 10:30 is the end time, not the start time. Corrected
  to 10:00.

### Task 008
- **Image:** `sample_04_correction_needed.png`
- **Question:** "On what date is the 'Team Sync' event scheduled?"
- **Golden answer (submitted):** "Wed 22"
- **Decision:** `APPROVE`
- **Note:** Event block position aligns with the Wed 22 column in the week view.

### Task 009
- **Image:** `sample_01_clean.png`
- **Question:** "How many items are visible in the sidebar?"
- **Golden answer (submitted):** "4"
- **Decision:** `CORRECT`
- **Note:** Five items are listed (Documents, Q3_Report_Final.xlsx, Photos, Downloads,
  Presentation.pptx). Corrected to 5.

### Task 010
- **Image:** `sample_02_ambiguous.png`
- **Question:** "Is cell A1 labeled 'Total Budget'?"
- **Golden answer (submitted):** "Yes"
- **Decision:** `APPROVE`
- **Note:** Directly matches the visible cell label.

### Task 011
- **Image:** `sample_03_unusable.png`
- **Question:** "Is any text visible in the document?"
- **Golden answer (submitted):** "No readable text is visible."
- **Decision:** `APPROVE`
- **Note:** Unlike Task 006, this question can actually be answered from a failed render — the
  correct answer *is* "no text visible," so this is not an unusable case. Shows that
  `FLAG_UNUSABLE` applies to the question being asked, not the image in isolation.

### Task 012
- **Image:** `sample_04_correction_needed.png`
- **Question:** "What is the name of the month shown in the calendar?"
- **Golden answer (submitted):** "june"
- **Decision:** `CORRECT`
- **Note:** Header reads "July 2026." Also flagged for the pattern noted in `PATTERN_REPORT.md`
  (Pattern A).

### Task 013
- **Image:** `sample_01_clean.png`
- **Question:** "What file type is 'Presentation.pptx'?"
- **Golden answer (submitted):** "Word document"
- **Decision:** `CORRECT`
- **Note:** ".pptx" extension indicates a PowerPoint presentation, not a Word document.

### Task 014
- **Image:** `sample_02_ambiguous.png`
- **Question:** "What file is this spreadsheet?"
- **Golden answer (submitted):** "Budget.xlsx"
- **Decision:** `APPROVE`
- **Note:** Matches the window title bar exactly.

### Task 015
- **Image:** `sample_04_correction_needed.png`
- **Question:** "What year is displayed in the calendar header?"
- **Golden answer (submitted):** "2025"
- **Decision:** `CORRECT`
- **Note:** Header reads "July 2026." Also flagged for Pattern A.

### Task 016
- **Image:** `sample_03_unusable.png`
- **Question:** "What application is the window titled as?"
- **Golden answer (submitted):** "Document Viewer"
- **Decision:** `APPROVE`
- **Note:** Title bar text is legible even though the document body failed to render — title bar
  and body are evaluated independently.

---

**Batch summary:** 16 tasks reviewed \u2014 8 APPROVE, 6 CORRECT, 1 FLAG_AMBIGUOUS, 1 FLAG_UNUSABLE.
See `PATTERN_REPORT.md` for recurring-error analysis.
