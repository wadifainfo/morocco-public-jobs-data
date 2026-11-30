
# Morocco teacher recruitment exam, 28 November 2026: 1,001 corrected questions

The written tests of the national teacher recruitment exam held on **Saturday 28 November 2026** (CRMEF entry, primary and secondary), retyped from the real papers and answered question by question: **1,001 multiple-choice questions from 26 papers**, 485 in Arabic and 516 in French, each with the proposed answer, a short explanation and the reference behind it.

FR : les épreuves écrites du concours de recrutement des enseignants du 28 novembre 2026 (primaire et secondaire), 1 001 QCM corrigés avec explication et référence.
AR : مواضيع مباراة التعليم 28 نونبر 2026 (الابتدائي والثانوي): 1001 سؤال مصحح مع الشرح والمرجع.

**Not an official answer key.** The Ministry of National Education does not publish answer keys. These corrections are proposed by Wadifa Info; questions where more than one answer can be defended were left out (listed per paper in `papers.csv`).

## Coverage

| test | papers | questions |
|---|---|---|
| Education sciences (علوم التربية) | 2 | 74 |
| Didactics of the subject | 12 | 346 |
| Subject test (specialty) | 12 | 581 |

Primary (double track): Arabic, French, mathematics, sciences, education sciences, and the didactics of Arabic, French, mathematics and sciences. Secondary (collège and qualifiant): Arabic, French, mathematics, physics-chemistry, SVT, philosophy, history-geography, Islamic education, computer science, education sciences, and the didactics of eight subjects.

## Files

| file | content |
|---|---|
| `questions.jsonl` | one corrected question per line |
| `questions.csv` | same rows (UTF-8 with BOM, options joined with ` \| `) |
| `papers.csv` | one row per paper: questions on the paper, corrected, not corrected, video, PDF |

## Columns (`questions`)

| column | description |
|---|---|
| id | `<paper_id>-q<number>` |
| paper_id | paper identifier (`pri-…` primary, `sec-…` secondary) |
| level | `primary` or `secondary` |
| subject | subject of the paper (French label) |
| test | `education_sciences`, `didactics` or `subject` |
| language | language of the question (`ar` or `fr`) |
| question_number | number of the question on the paper |
| context | shared text or situation, when the question has one |
| question, options | question text and the answer choices, as printed |
| answer_letter, answer_text | proposed answer |
| explanation | why this answer, in one or two sentences |
| reference | author, text or official document behind the answer |
| video_url | correction video of the paper (Wadifa Info on YouTube) |
| correction_pdf_url | correction of the paper as a PDF |
| page_url | all corrections of the 28 November exam on wadifa-info.com |

## Source and method

Papers come from photos published by candidates and teacher pages after the exam; every question was retyped and checked against the scan. Each answer was checked against the references cited in `reference`; contested items were dropped rather than guessed. Results of the written exam are announced by the ministry (expected 9 December 2026).

- All corrections, by subject: https://www.wadifa-info.com/fr/corrige-examen/concours-enseignants-28-nov-2026
- Topics study (education sciences 2026): https://www.wadifa-info.com/fr/corrige-examen/themes-sciences-education-2026
- Past papers of the teacher exam: https://www.wadifa-info.com/fr/modeles-concours
- Correction videos (playlist): https://www.youtube.com/playlist?list=PLF9U-2jw487c

## Citation

Wadifa Info (2026). *Morocco teacher recruitment exam, 28 November 2026 — 1,001 corrected questions*. Hugging Face. https://huggingface.co/datasets/wadifainfo/morocco-teacher-exam-2026-11-28-corrected

Licence CC BY 4.0: reuse with a link to https://www.wadifa-info.com.
