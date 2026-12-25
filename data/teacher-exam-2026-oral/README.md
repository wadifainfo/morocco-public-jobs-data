# Teacher recruitment exam 2026 (Morocco): candidates admitted to the oral, by region and subject

How many candidates reached the oral of Morocco's teacher recruitment exam (مباراة التعليم, written test of 28 November 2026), in each regional academy and subject? The Ministry of Education publishes the lists of admitted candidates, not the totals. Wadifa Info counted them.

**Headline:** 28,297 candidates admitted to the oral for 17,953 posts, about 1.6 candidates per post.

| Regional academy | Admitted to the oral |
|---|---|
| Tanger-Tétouan-Al Hoceïma | 5,389 |
| Casablanca-Settat | 4,462 |
| Rabat-Salé-Kénitra | 4,267 |
| Fès-Meknès | 3,706 |
| Marrakech-Safi | 2,769 |
| L'Oriental | 2,485 |
| Souss-Massa | 1,760 |
| Béni Mellal-Khénifra | 1,585 |
| Drâa-Tafilalet | 1,142 |
| Laâyoune-Sakia El Hamra | 385 |
| Guelmim-Oued Noun | 276 |
| Dakhla-Oued Ed-Dahab | 71 |

The Ministry's own figures for the earlier stages: 301,373 applications, 124,971 candidates kept after preselection, 125,009 invited to the written test and 108,411 present (86.72 %).

- **File:** `oral_admissions_by_region_subject.csv` (276 rows, UTF-8 with BOM).
- **Method:** distinct exam numbers in the 48 official lists of 10 December 2026 (12 academies, 4 lists each), compared with the application numbers: no duplicate found. The four Dakhla lists are scanned images and were counted by eye. Later additions to the lists are not included.
- **Limits:** this is a count by Wadifa Info, not a Ministry figure. Posts are national: the official annex does not split them by region, so do not compute a regional success rate.
- **No personal data:** counts only, no names or candidate numbers.
- **Page:** [French](https://www.wadifa-info.com/fr/concours-enseignement-2026-en-chiffres) · [Arabic](https://www.wadifa-info.com/مباراة-التعليم-2026-بالأرقام). Related: [every corrected question of the written test](../teacher-exam-2026-11-28/).
- **Licence:** CC BY 4.0. Credit as "Source : Wadifa Info" with a link to the page.

| Column | Meaning |
|---|---|
| `region_ar`, `region_fr` | Regional academy where the candidate sat the exam |
| `cycle` | Primary, lower secondary (collégial), upper secondary (qualifiant), or the list shared by both (French and mathematics) |
| `specialite_ar`, `specialite_fr` | Subject |
| `admis_oral` | Candidates admitted to the oral |
| `places_nationales` | Posts for that subject in the whole country (repeated on each regional row: do not add up) |
