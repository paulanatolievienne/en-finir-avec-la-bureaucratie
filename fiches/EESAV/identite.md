---
entite: EESAV
bloc: identite
nom_officiel: Ecoles d'enseignement supérieur agricole et vétérinaire
sigle:
siren: aucun
categorie_juridique: aucun
statut_juridique: Catégorie d'opérateurs regroupant 4 établissements publics à caractère scientifique, culturel et professionnel (EPSCP) et 6 établissements publics à caractère administratif (EPA)
tutelle:
  - Ministre chargé de l'agriculture
  - Ministre chargé de l'enseignement supérieur, associé à la tutelle
texte_fondateur: Code rural et de la pêche maritime, art. L. 812-1 à L. 812-3 (enseignement supérieur agricole et vétérinaire public), D. 812-1 (liste des établissements) et R. 812-2 (statut d'EPA des établissements autres que ceux des 1° à 6° de l'art. D. 812-1)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054060176
annee_creation:
siege:
site_officiel: aucun
perimetre: categorie
perimetre_motif: La ligne « Ecoles d'enseignement supérieur agricole et vétérinaire » du jaune « Opérateurs de l'État » du PLF 2027 regroupe 10 opérateurs distincts (4 EPSCP, 6 EPA), tous rattachés au programme 142 « Enseignement supérieur et recherche agricoles ».
rattachement:
sources:
  - nom_officiel, statut_juridique, perimetre: https://data.economie.gouv.fr/explore/assets/plf-2027-liste-d-operateurs-par-programme-et-ministere/view/?refine=nom_categorie%3AEcoles+d%27enseignement+sup%C3%A9rieur+agricole+et+v%C3%A9t%C3%A9rinaire
  - nom_officiel, perimetre: https://data.economie.gouv.fr/explore/assets/plf-2027-operateurs-emplois-des-operateurs/view/?refine=categorie_d_operateur%3AEcoles+d%27enseignement+sup%C3%A9rieur+agricole+et+v%C3%A9t%C3%A9rinaire
  - nom_officiel, statut_juridique, perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?refine=nom_categorie:Ecoles%20d%27enseignement%20sup%C3%A9rieur%20agricole%20et%20v%C3%A9t%C3%A9rinaire&limit=100
  - tutelle, texte_fondateur, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054060176
  - tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000046774709
  - texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029595528
  - tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029595525
  - texte_fondateur, statut_juridique: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000039740435
  - statut_juridique: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000052219585
---

## Notes

- **perimetre : categorie.** Dans le jeu de données « PLF 2027 – Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr, champ `nom_categorie` = « Ecoles d'enseignement supérieur agricole et vétérinaire »), la ligne regroupe 10 opérateurs : 4 de statut « EPSCP » et 6 de statut « EPA ». Tous relèvent du programme 142 « Enseignement supérieur et recherche agricoles » (mission « Recherche et enseignement supérieur ») et du ministère « Agriculture, agro-alimentaire et souveraineté alimentaire ». Le jeu de données « PLF 2027 – Emplois des opérateurs » donne la même catégorie au niveau agrégé (`categorie_d_operateur` = « Ecoles d'enseignement supérieur agricole et vétérinaire », programme 142 : 1 153 emplois rémunérés par l'opérateur sous plafond au PLF 2027, 1 127 en LFI 2026). Ces 10 opérateurs sont exactement les 10 établissements que l'art. D. 812-1 du code rural et de la pêche maritime cite comme composant « l'enseignement supérieur agricole public relevant du ministre chargé de l'agriculture » (1°, 2° et 5° à 12° ; les 3° et 4° sont abrogés). Chacun figure aussi sous son propre identifiant dans `data/entites.json` (vague 4, dernière colonne du tableau) : ils auront leur propre fiche, et `rattachement` est laissé vide.
- **nom_officiel** : intitulé de la catégorie dans le jaune « Opérateurs de l'État » du PLF 2027 (jeux de données ci-dessus). Ce n'est pas le nom d'une personne morale.
- **siren : aucun, categorie_juridique : aucun.** La catégorie n'a pas de personnalité morale propre : chaque établissement est une personne morale distincte (art. L. 812-2 : les établissements « jouissent de la personnalité civile et de l'autonomie financière et constituent des établissements publics nationaux »), avec son propre SIREN (tableau ci-dessous).
- **statut_juridique** : décompte des statuts donnés par la liste du PLF 2027. Il concorde avec les textes : l'art. R. 812-2 dispose que « Les établissements d'enseignement supérieur agricole publics, à l'exception des établissements énumérés aux 1° à 6° de l'article D. 812-1, sont des établissements publics à caractère administratif » ; les quatre établissements restants (AgroParisTech, Institut Agro, Vet Agro Sup, Oniris) sont cités à l'art. D. 711-3 du code de l'éducation (« statut de grand établissement fixé par l'article L. 717-1 », 1°, 12°, 15° et 17°). Dans Sirene, les 4 EPSCP ont la nature juridique 7383 et les 6 EPA la nature 7384.
- **tutelle** : la catégorie n'a pas de personnalité morale, mais les textes qui la définissent désignent les ministres pour l'ensemble de ses établissements : l'art. D. 812-1 vise « l'enseignement supérieur agricole public relevant du ministre chargé de l'agriculture » ; l'art. L. 812-1 dispose que « Le ministre chargé de l'enseignement supérieur est associé à la tutelle et à la définition du projet pédagogique des établissements d'enseignement supérieur agricoles publics » ; l'art. L. 812-3 prévoit la transmission des délibérations des conseils d'administration « au ministre de l'agriculture » ou conjointement « au ministre de l'agriculture et au ministre chargé de l'enseignement supérieur ». La tutelle propre de chaque établissement (texte statutaire) est à établir dans sa fiche. L'art. D. 812-27 place en outre la formation au diplôme d'État de paysagiste « sous la tutelle conjointe des ministres chargés de l'agriculture, de l'enseignement supérieur et de l'architecture ».
- **texte_fondateur** : la catégorie n'a pas d'acte de création. Les textes retenus sont ceux qui fixent le cadre commun : L. 812-1 (objet de l'enseignement supérieur agricole public), L. 812-2 (personnalité morale des établissements), L. 812-3 (« Les établissements d'enseignement supérieur agricole publics sont créés par décret et dirigés par un directeur »), D. 812-1 (liste des établissements) et R. 812-2 (statut d'EPA). Les décrets propres à chaque établissement sont à reprendre dans sa fiche.
- Textes lus dans les données ouvertes de la DILA : archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), texte LEGITEXT000006071367, intitulé « Code rural et de la pêche maritime ». Articles en vigueur utilisés : L. 812-1 (LEGIARTI000046774709, version du 23/12/2022), L. 812-2 (LEGIARTI000029595528, version du 15/10/2014), L. 812-3 (LEGIARTI000029595525, version du 15/10/2014), D. 812-1 (LEGIARTI000054060176, version du 11/05/2026), D. 812-27 (LEGIARTI000036298353, version du 29/12/2017), R. 812-2 (LEGIARTI000039740435, version du 28/12/2019). J'ai aussi parcouru les archives quotidiennes LEGI du 08/11/2026 au 21/12/2026 (`LEGI_20261108-210452` à `LEGI_20261221-220843`) : D. 812-1 y est republié (archives du 05/12 et du 07/12/2026) avec le même identifiant, le même texte et la même date de début ; aucune n'y crée de nouvelle version des autres articles cités. Code de l'éducation (même archive globale, texte LEGITEXT000006071191) : D. 711-3 (LEGIARTI000052219585, version du 10/09/2025) ; dans les archives quotidiennes du 08/11 au 21/12/2026, il n'est republié qu'une fois (`LEGI_20261216-221227`), avec le même identifiant et le même texte. Légifrance refuse l'accès automatique (403) : les liens Légifrance sont formés avec ces identifiants.
- **annee_creation** : laissée vide. Une catégorie budgétaire n'a pas d'année de création, et chaque établissement a la sienne. Les dates de création données par Sirene sont des dates d'immatriculation : je ne les reprends pas.
- **siege** : laissé vide. Chaque établissement a son siège (commune du siège Sirene dans le tableau).
- **site_officiel : aucun.** La catégorie n'a pas de site propre ; chaque établissement a le sien.
- **sigle** : vide, aucun sigle n'est donné pour la catégorie dans le PLF.

### Établissements de la catégorie (PLF 2027) et leur SIREN

Libellé, statut et SIREN tels que donnés par la liste du PLF 2027. Chaque SIREN a été vérifié le 22/12/2026 sur https://recherche-entreprises.api.gouv.fr/search?q=<SIREN> (nom, commune du siège, nature juridique, état) ; les 10 unités sont actives. Fiche lisible de chacune : https://annuaire-entreprises.data.gouv.fr/entreprise/<SIREN>. La colonne « D. 812-1 » donne le rang de l'établissement dans cet article du code rural ; la correspondance entre libellé du PLF et libellé du code se fait sur le nom. La dernière colonne donne l'identifiant de `data/entites.json` dont le nom correspond, sans vérification de fond.

| Libellé PLF 2027 | Statut (PLF) | SIREN | Sirene : nom (commune du siège), nature juridique, état | D. 812-1 | Identifiant voisin dans `data/entites.json` |
|---|---|---|---|---|---|
| INSTITUT DES SCIENCES ET INDUSTRIES DU VIVANT ET DE L'ENVIRONNEMENT AGRO PARIS TECH | EPSCP | 130002850 | INSTITUT NATIONAL DES SCIENCES ET INDUSTRIES DU VIVANT ET DE L'ENVIRONNEMENT (AGROPARISTECH) (PALAISEAU), 7383, active | 1° | AGROPARISTECH |
| INSTITUT NATIONAL D'ENSEIGNEMENT SUPERIEUR POUR L'AGRICULTURE, L'ALIMENTATION ET L'ENVIRONNEMENT | EPSCP | 130026222 | INSTITUT NATIONAL D'ENSEIGNEMENT SUPERIEUR POUR L'AGRICULTURE L'ALIMENTATION ET L'ENVIRONNEMENT (PARIS), 7383, active | 2° | INSTITUTAGRO |
| INSTITUT D’ENSEIGNEMENT SUPERIEUR ET DE RECHERCHE EN ALIMENTATION, SANTE ANIMALE, SCIENCES AGRONOMIQUES ET DE L’ENVIRONNEMENT | EPSCP | 130008584 | INSTITUT ENSEIGNEMENT SUPERIEUR ET RECHERCHE EN ALIMENTATION SANTE ANIMALE SCIENCES AGRONOMIQUES ET ENVIRONNEMENT (VET AGRO SUP) (MARCY-L'ETOILE), 7383, active | 5° | VETAGROSUP |
| ECOLE NATIONALE VETERINAIRE AGROALIMENTAIRE ET DE L'ALIMENTATION NANTES ATLANTIQUE | EPSCP | 130008535 | ECOLE NATIONALE VETERINAIRE, AGROALIMENTAIRE ET DE L'ALIMENTATION, NANTES-ATLANTIQUE (ONIRIS VETAGROBIO NANTES) (NANTES), 7383, active | 6° | ENVAA |
| ECOLE NATIONALE VETERINAIRE D'ALFORT | EPA | 199406083 | ECOLE NATIONALE VETERINAIRE D'ALFORT (ENVA) (MAISONS-ALFORT), 7384, active | 7° | ENVA |
| ECOLE NATIONALE VETERINAIRE DE TOULOUSE | EPA | 193101532 | ECOLE NATIONALE VETERINAIRE DE TOULOUSE (ENVT) (TOULOUSE), 7384, active | 8° | ENVT |
| ECOLE NATIONALE SUPERIEURE DU PAYSAGE | EPA | 197820194 | ECOLE NATIONALE SUPERIEURE DE PAYSAGE DE VERSAILLES (ENSP) (VERSAILLES), 7384, active | 9° | ENSP |
| ECOLE NATIONALE SUPERIEURE DE FORMATION DE L'ENSEIGNEMENT AGRICOLE | EPA | 193101433 | ECOLE NATIONALE SUPERIEURE DE FORMATION DE L'ENSEIGNEMENT AGRICOLE (ENSFEA) (AUZEVILLE-TOLOSANE), 7384, active | 10° | ENSFEA |
| ECOLE NATIONALE SUPERIEURE DES SCIENCES AGRONOMIQUES DE BORDEAUX AQUITAINE BORDEAUX SCIENCES AGRO | EPA | 193302031 | ECOLE NATIONALE SUPERIEURE DES SCIENCES AGRONOMIQUES DE BORDEAUX AQUITAINE BORDEAUX SCIENCES AGRO (GRADIGNAN), 7384, active | 11° | BORDEAUXSCIENCESAGRO |
| ECOLE NATIONALE DU GENIE DE L'EAU ET DE L'ENVIRONNEMENT DE STRASBOURG | EPA | 196701890 | ECOLE NATIONALE DU GENIE DE L'EAU ET DE L'ENVIRONNEMENT DE STRASBOURG (ENGEES) (STRASBOURG), 7384, active | 12° | ENGEES |
