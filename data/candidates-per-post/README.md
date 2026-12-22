# Morocco public recruitment 2026: candidates called to the written exam, per post

How hard is it to get a civil-service job in Morocco? No official applicant statistics are published per competition. But the call-up list for the written exam (*liste des candidats convoqués*), published for each competition on emploi-public.ma, lists every candidate kept after the file preselection. Wadifa Info counted the candidates in those official lists and divided by the number of posts in the notice.

**Headline (134 competitions, notices published 20 January – 24 November 2026):** 217,923 candidates called to the written exam for 9,394 posts. Median **15.6 candidates per post**; half of the competitions fall between 7.4 and 33.8.

| Grade family | Competitions | Posts | Candidates called | Median per post |
|---|---|---|---|---|
| Rédacteur (court and administrative clerks) | 3 | 355 | 39,637 | 139.4 |
| Inspecteur | 2 | 40 | 2,814 | 124.0 |
| Cadre (public companies) | 6 | 178 | 6,202 | 32.1 |
| Ingénieur / architecte | 23 | 743 | 27,765 | 20.2 |
| Technicien | 30 | 1,925 | 55,413 | 19.9 |
| Administrateur | 19 | 894 | 21,644 | 16.2 |
| Adjoint administratif / technique | 7 | 242 | 9,974 | 9.1 |
| Infirmier / technicien de santé | 9 | 2,659 | 16,905 | 5.3 |
| Médecin | 5 | 90 | 228 | 2.7 |

- **Files:** `candidates_per_post_by_concours.csv` (134 rows), `candidates_per_post_by_grade_family.csv` (UTF-8 with BOM).
- **What is counted:** candidates **called to the written exam**, i.e. after the file preselection. The number of applicants is higher and is not published.
- **Method:** every competition of 2026 with at least 10 posts and a call-up list on emploi-public.ma (283). Candidates = unique national ID numbers (CIN) in the list, or unique exam numbers where the list shows no CIN (`count_method` = `cin` or `exam_no`). Checked on the ONCF Bac+5 list: 13,952 counted vs 13,956 exam codes. Left out: scanned lists without a text layer (78), lists whose text could not be read reliably (fewer than 3 or more than 80 candidates per page), and lists with fewer candidates than posts (partial lists, e.g. one exam centre). A competition with several lists is counted once, from its first list.
- **No personal data:** counts only. No names or ID numbers are stored.
- **Licence:** CC BY 4.0. Credit as "Source : Wadifa Info" with the `page_fr` of each row you reuse.
- **Source:** official call-up lists (`official_list`) on emploi-public.ma, counted by Wadifa Info on 20 December 2026. Each competition's page on Wadifa Info (`page_fr`, `page_ar`) has the notice, the lists and past exam papers. Related: [results timing](../results-timing/), [ONCF Bac+5 2026: 13,956 called for 100 posts](https://www.wadifa-info.com/fr/concours-oncf#cadres-bac5-2026).

## Columns: `candidates_per_post_by_concours.csv`
| Column | Meaning |
|---|---|
| `offer_id` | Competition id on Wadifa Info |
| `employer_fr`, `employer_ar`, `grade_fr`, `grade_ar` | Recruiting administration and grade, as published |
| `grade_family` | Grade family used in the summary table |
| `posts` | Posts in the notice |
| `candidates_called_written` | Unique candidates in the call-up list |
| `candidates_per_post` | `candidates_called_written / posts` |
| `count_method` | `cin` (unique ID numbers) or `exam_no` (unique exam numbers) |
| `list_pages` | Pages in the official list |
| `notice_published` | Notice publication date |
| `page_fr`, `page_ar` | The competition on Wadifa Info |
| `official_list` | The list on emploi-public.ma (the reference) |

## Written to oral: `recruitment_funnel_by_concours.csv` (added 22 December 2026)
For 67 of the 134 competitions, the oral call-up list (*liste des candidats convoqués à l'oral*) on emploi-public.ma could be counted the same way. Across them, 93,253 candidates were called to the written exam and **14,270 to the oral**, for 3,991 posts.

- Median **2.8 candidates called to the oral per post** (half between 2.0 and 4.1).
- Median **15.0 % of written-exam candidates reach the oral**, about 1 in 7 (half between 9.0 % and 26.0 %).

Left out: scanned or unreadable oral lists, oral lists with fewer names than posts (partial lists) and oral lists as long as the written list (no written filter). Columns: `called_written`, `called_oral`, `oral_per_post` (= `called_oral / posts`), `written_to_oral_pct` (= `100 × called_oral / called_written`), plus the identifiers above. Final lists are not summarised: many mix the main list and the waiting list, or are scanned.
