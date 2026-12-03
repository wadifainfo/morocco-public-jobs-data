# Moroccan Darija narration lines: written and spoken forms

**6,524 narration lines (about 70,700 spoken words) in Moroccan Darija**, from 131 public videos (88 long, 43 Shorts) published between 12 October and 3 December 2026 on the [Wadifa Info YouTube channel](https://www.youtube.com/@wadifainfo). The videos explain public-sector recruitment exams in Morocco (police, teachers, health, justice, education sciences quizzes, salaries).

Each line comes in two forms written by the channel for its narration:

| Column | Meaning |
|---|---|
| `video_id` | YouTube video id (see the `videos` config for title, date, format and URL) |
| `line` | Line number in the video's script |
| `caption` | The on-screen caption: Darija with digits (`السؤال 53`, `16/10`) |
| `spoken` | What is said: numbers written out as spoken Darija (`السؤال تلاتة وخمسين`), Moroccan phrasing, option numbers as `رقم تلاتة` |
| `differs` | `True` when the spoken form differs from the caption (ignoring spaces and punctuation): 5,835 lines |

**Why it may be useful:** openly licensed Darija text is scarce, and pairs of written vs spoken forms are rarer. 4,961 captions contain digits, so the set doubles as a Darija number-normalisation resource (digits → spoken Darija numerals such as تلاتة، طناش، سبعة وربعين).

## Limits
- The lines mix Darija narration with exam questions quoted as printed on the papers, which are often in Modern Standard Arabic and sometimes in French.
- One register and one domain (exam preparation, public jobs); written by one team.
- Exam answers in the scripts are Wadifa Info's proposed corrections, not official keys.

## Source and licence
Scripts written by Wadifa Info for the videos listed in `videos.csv`. Licence CC BY 4.0: credit "Wadifa Info" with a link to https://www.wadifa-info.com or to the video.

Related: [exam MCQ evaluation set](https://huggingface.co/datasets/wadifainfo/morocco-civil-service-exam-mcq-eval) · [teacher exam 28 Nov 2026, 1,135 corrected questions](https://huggingface.co/datasets/wadifainfo/morocco-teacher-exam-2026-11-28-corrected) · [videos with transcripts on wadifa-info.com](https://www.wadifa-info.com/videos) · [all Wadifa Info datasets](https://huggingface.co/wadifainfo)
