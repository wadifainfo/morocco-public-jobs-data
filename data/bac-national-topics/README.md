# Moroccan national baccalaureate, science streams: which topics come up most (2016–2026)

For each national exam in mathematics, physics-chemistry and life and earth sciences (SVT), this dataset records which programme topics appear in the paper. **150 exams**, normal and catch-up sessions, 2016 to 2026.

| Subject | Stream | Exams | Five most frequent topics (number of exams) |
|---|---|---|---|
| Mathématiques | Sciences expérimentales | 18 | Nombres complexes (18); Suites numériques (18); Étude de fonctions (ln, exponentielle) (18); Calcul intégral (17); Probabilités (15) |
| Mathématiques | Sciences mathématiques | 16 | Nombres complexes (16); Étude de fonctions (ln, exponentielle) (16); Suites numériques (15); Arithmétique dans Z (15); Structures algébriques (14) |
| Physique-chimie | SVT | 19 | Condensateur et dipôle RC (19); Bobine et circuits RL, LC, RLC (19); Acides, bases, pH et dosage (19); Ondes et diffraction (12); Transformations nucléaires, radioactivité (11) |
| Physique-chimie | Sciences mathématiques | 17 | Condensateur et dipôle RC (17); Acides, bases, pH et dosage (17); Bobine et circuits RL, LC, RLC (16); Ondes et diffraction (13); Transformations nucléaires, radioactivité (12) |
| Physique-chimie | Sciences physiques | 20 | Bobine et circuits RL, LC, RLC (20); Acides, bases, pH et dosage (20); Condensateur et dipôle RC (18); Ondes et diffraction (16); Transformations nucléaires, radioactivité (15) |
| Sciences de la vie et de la terre | SVT | 20 | Consommation de la matière organique et énergie (20); Lois statistiques de l'hérédité (croisements) (20); Information génétique (ADN, protéines, mutations) (19); Muscle et contraction musculaire (17); Génétique humaine et maladies génétiques (17) |
| Sciences de la vie et de la terre | Sciences mathématiques | 19 | Lois statistiques de l'hérédité (croisements) (19); Génétique humaine et maladies génétiques (19); Biométrie (variation quantitative) (19); Information génétique (ADN, protéines, mutations) (12); Génétique des populations (12) |
| Sciences de la vie et de la terre | Sciences physiques | 21 | Consommation de la matière organique et énergie (21); Lois statistiques de l'hérédité (croisements) (21); Information génétique (ADN, protéines, mutations) (19); Chaînes de montagnes et tectonique des plaques (17); Déchets, pollution et environnement (16) |

- **Files:** `bac_national_topics_summary.csv` (61 rows: subject × stream × topic), `bac_national_topics_by_exam.csv` (1,144 rows: exam × topic, 0 or 1, with a link to each paper). UTF-8 with BOM.
- **Method:** text recognition of the French-language edition (*option française*) of each paper. A topic counts when the cover page names it or when its terms appear at least twice in the paper. The rarest cases were read by eye.
- **Limits:** this is a count by Wadifa Info, not an official figure; an error on one or two papers per topic is possible. Some sessions are missing, so totals differ between streams. Absence in the past does not take a topic out of the programme: the reference is the official [exam framework](https://www.wadifa-info.com/fr/cadres-de-reference-examens-maroc). The 2020 and 2021 exams were adapted to the pandemic.
- **Page:** [French](https://www.wadifa-info.com/fr/themes-frequents-examen-national-bac-sciences) · [Arabic](https://www.wadifa-info.com/الدروس-الأكثر-تكرارا-في-الامتحان-الوطني-علوم)
- **Licence:** CC BY 4.0. Credit as "Source : Wadifa Info" with a link to the page.

| Column | Meaning |
|---|---|
| `subject_fr`, `stream_fr` | Subject and stream (*Sciences expérimentales* covers the physics and SVT streams, which share the maths paper) |
| `topic_ar`, `topic_fr` | Topic |
| `exams_with_topic`, `exams`, `share_pct` | Exams with the topic, exams read, percentage |
| `year`, `session` | Exam session (`normale` or `rattrapage`) |
| `present` | 1 if the topic is in the paper |
| `paper_id`, `paper_url` | The paper on Wadifa Info |
