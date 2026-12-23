# Index of Moroccan public-sector exam papers

An index of **18,066 past Moroccan exam papers**, refreshed on 23 December 2026. **6,686 are public recruitment, entrance and professional exams** (مباريات / concours, 1987–2026) and **4,829 of these have a worked correction**; the rest are 9,871 school exams and 1,509 OFPPT vocational exams (full correction texts: [Hugging Face](https://huggingface.co/datasets/wadifainfo/morocco-public-exam-corrections)). Each row points to the paper's page (Arabic and French), where the PDF can be viewed.

| Column | Meaning |
|---|---|
| `id` | Paper id on Wadifa Info |
| `exam_type` | `concours` = public recruitment, entrance or professional exam (6,686 papers, 4,829 corrected); `school` = baccalaureate, lower-secondary and primary exams (9,871); `ofppt` = vocational-training exams (1,509). Assigned by title keywords |
| `title_ar`, `title_fr` | Title |
| `employer_ar`, `employer_fr` | Ministry or body that set the exam (empty when unknown) |
| `grade_fr`, `specialty_fr` | Grade and specialty when known |
| `year` | Exam year |
| `has_correction` | 1 if the page has a worked correction |
| `url_ar`, `url_fr` | Paper page |
| `quiz_questions` | Number of questions in the interactive QCM built from this paper (empty when there is none) |
| `quiz_url_ar`, `quiz_url_fr` | Interactive QCM: practice, timed exam, random 20, review of mistakes. Answers come only from the published correction or the official key printed on the paper |

- This is an **index only**: no paper text is included. The papers were set by the public bodies named in each row; most come from official websites, emploi-public.ma and the Concours National Commun (CNC).
- **Browse by exam family:** https://www.wadifa-info.com/fr/modeles-concours (Arabic: https://www.wadifa-info.com/نماذج-مباريات)
- **Licence of this index:** CC BY 4.0.
