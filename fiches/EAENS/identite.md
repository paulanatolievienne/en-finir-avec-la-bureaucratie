---
entite: EAENS
bloc: identite
nom_officiel: Ecoles d'architecture - Ecoles nationales supérieures d'architecture
sigle:
siren: aucun
categorie_juridique: aucun
statut_juridique: Catégorie d'opérateurs regroupant les écoles nationales supérieures d'architecture, établissements publics administratifs
tutelle:
  - Ministre chargé de l'architecture
  - Ministre chargé de l'enseignement supérieur
texte_fondateur: Code de l'éducation, art. L. 752-1, L. 752-2, R. 752-1, R. 752-2 et D. 752-5
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000036614885
annee_creation:
siege:
site_officiel: aucun
perimetre: categorie
perimetre_motif: La ligne « Ecoles d'architecture - Ecoles nationales supérieures d'architecture » du jaune « Opérateurs de l'État » du PLF 2027 regroupe 21 opérateurs distincts, tous au statut EPA, rattachés au programme 361 « Transmission des savoirs et démocratisation de la culture ».
rattachement:
sources:
  - nom_officiel, statut_juridique, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-liste-d-operateurs-par-programme-et-ministere/
  - nom_officiel, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - statut_juridique, tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000036614885
  - texte_fondateur, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051115102
  - texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000036614913
  - texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000046774802
  - texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000041598828
---

## Notes

- **perimetre : categorie.** Dans le jeu de données « PLF 2027 – Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr, champ `nom_categorie` = « Ecoles d'architecture - Ecoles nationales supérieures d'architecture »), la ligne regroupe 21 opérateurs. Tous ont le statut « EPA », relèvent du programme 361 « Transmission des savoirs et démocratisation de la culture » (mission « Culture ») et du ministère « Culture ». Le jeu de données « PLF 2027 – Emplois des opérateurs » contient la même catégorie au niveau agrégé (`categorie_d_operateur` identique, programme 361 : 762 emplois rémunérés par les opérateurs sous plafond au PLF 2027). L'art. D. 752-5 du code de l'éducation énumère les 21 écoles nationales supérieures d'architecture ; ce sont les mêmes que celles du PLF (tableau ci-dessous). Ces écoles figurent aussi sous leur propre identifiant dans `data/entites.json` (vague 4, par exemple ENSA-7 pour la Bretagne, ENSAP pour Paris-Val de Seine, ainsi que les lignes ODAC ENSAM-VALLEE, ENSAC-FERRAND et ENSAP-LILLE) : elles auront leur propre fiche, et `rattachement` est laissé vide.
- **nom_officiel** : intitulé de la catégorie dans le jaune « Opérateurs de l'État » du PLF 2027 (jeux de données ci-dessus). Ce n'est pas le nom d'une personne morale.
- **siren : aucun, categorie_juridique : aucun.** La catégorie n'a pas de personnalité morale propre : chaque école est une personne morale distincte, avec son propre SIREN (tableau ci-dessous, toutes de nature juridique 7384 dans Sirene, « Autre établissement public national d'enseignement » d'après l'avis de situation Sirene de l'école de Lyon, https://api-avis-situation-sirene.insee.fr/identification/pdf/19690184700018).
- **statut_juridique** : art. R. 752-2 du code de l'éducation : « Les écoles nationales supérieures d'architecture mentionnées à l'article L. 752-1 sont des établissements d'enseignement supérieur et de recherche, constitués sous la forme d'établissement public administratif qui relèvent du ministre chargé de l'architecture ». La liste du PLF 2027 donne le statut « EPA » aux 21 opérateurs.
- **tutelle** : même art. R. 752-2 : les écoles « sont placés sous la tutelle conjointe de ce ministre [chargé de l'architecture] et du ministre chargé de l'enseignement supérieur ». La catégorie elle-même est un regroupement budgétaire ; la tutelle indiquée est celle que le texte fixe pour chacune des écoles qui la composent.
- **texte_fondateur** : la catégorie n'a pas d'acte de création. Les textes retenus fixent le cadre commun des écoles : art. L. 752-1 (dispositions applicables aux écoles d'architecture relevant du ministre chargé de l'architecture, accréditation), L. 752-2 (missions), R. 752-1 (qui renvoie, pour les écoles nationales supérieures d'architecture, à la section unique du chapitre et au chapitre II du décret n° 2018-109 du 15 février 2018), R. 752-2 (statut et tutelle) et D. 752-5 (liste des 21 écoles). L'art. D. 752-5 précise que les écoles de Clermont-Ferrand, Grenoble, Lille, Montpellier, Nantes, Paris-Est, Paris-Malaquais et Saint-Etienne sont « établissement-composante » d'une université (respectivement Université Clermont Auvergne, Université Grenoble Alpes, Université de Lille, Université de Montpellier Paul-Valéry, Nantes Université, Université Gustave Eiffel, Université Paris sciences et lettres, Université Jean Monnet). Je n'ai pas lu le décret n° 2018-109 lui-même et ne le cite pas comme source.
- Textes lus dans les données ouvertes de la DILA : archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), texte LEGITEXT000006071191, intitulé « Code de l'éducation ». Articles en vigueur utilisés : L. 752-1 (LEGIARTI000046774802, version du 23/12/2022), L. 752-2 (LEGIARTI000041598828, version du 12/02/2020), R. 752-1 (LEGIARTI000036614913, version du 18/02/2018), R. 752-2 (LEGIARTI000036614885, version du 18/02/2018), D. 752-5 (LEGIARTI000051115102, version du 01/03/2025, issue de l'art. 2 du décret n° 2025-95 du 30 janvier 2025). Légifrance refuse l'accès automatique (403) : les liens Légifrance sont formés avec ces identifiants. Les mises à jour quotidiennes de LEGI postérieures au 08/11/2026 n'ont pas été consultées.
- **annee_creation** : laissée vide. Une catégorie budgétaire n'a pas d'année de création, et chaque école a la sienne. Les dates de création données par Sirene sont des dates d'immatriculation : je ne les reprends pas.
- **siege** : laissé vide. Chaque école a son siège (commune du siège Sirene indiquée dans le tableau).
- **site_officiel : aucun.** La catégorie n'a pas de site propre ; chaque école a le sien.
- **sigle** : vide, aucun sigle n'est donné pour la catégorie dans le PLF.

### Écoles de la catégorie (PLF 2027) et leur SIREN

Libellé et SIREN tels que donnés par la liste du PLF 2027. Chaque SIREN a été vérifié le 22/12/2026 sur https://recherche-entreprises.api.gouv.fr/search?q=<SIREN> (nom, commune du siège, état, nature juridique). Fiche lisible : https://annuaire-entreprises.data.gouv.fr/entreprise/<SIREN>. Les 21 unités sont actives et ont la nature juridique 7384. Le libellé PLF « MARNE-VALLEE » (SIREN 199322306) correspond dans Sirene à l'École nationale supérieure d'architecture de Paris-Est, nom donné aussi par l'art. D. 752-5 (13°). L'école de La Réunion (SIREN 940431091) a été immatriculée dans Sirene le 01/03/2025, date d'entrée en vigueur de la version actuelle de l'art. D. 752-5, qui la mentionne (21°).

| Libellé PLF 2027 | SIREN (PLF) | Sirene : nom (commune du siège), état, nature juridique |
|---|---|---|
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE BRETAGNE | 193500899 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE BRETAGNE (ENSA) (RENNES), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE CLERMONT-FERRAND | 196312870 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE CLERMONT-FERRAND (ENSA) (CLERMONT-FERRAND), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE GRENOBLE | 193801412 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE GRENOBLE (ENSA) (GRENOBLE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE LA REUNION | 940431091 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE LA REUNION (ENSA) (LE PORT), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE LYON | 196901847 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE LYON (ENSA) (VAULX-EN-VELIN), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE MARNE-VALLEE | 199322306 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE PARIS-EST (ENSA) (CHAMPS-SUR-MARNE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE MARSEILLE | 191302363 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE MARSEILLE (ENSA) (MARSEILLE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE MONTPELLIER | 193401320 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE MONTPELLIER (ENSA) (MONTPELLIER), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE NANCY | 195401351 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE NANCY (EAN) (NANCY), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE NANTES | 194401048 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE NANTES (ENSA) (NANTES), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE NORMANDIE | 197601644 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE NORMANDIE (ENSA) (DARNETAL), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE PARIS BELLEVILLE | 197518772 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE PARIS-BELLEVILLE (ENSA) (PARIS), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE PARIS LA VILLETTE | 197518756 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE PARIS LA VILLETTE (ENSA) (PARIS), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE PARIS MALAQUAIS | 180092215 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE PARIS-MALAQUAIS (ENSA) (PARIS), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE PARIS VAL DE SEINE | 180092207 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE PARIS-VAL DE SEINE (ENSA) (PARIS), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE ST-ETIENNE | 194216149 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE SAINT-ETIENNE (ENSA) (SAINT-ETIENNE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE STRASBOURG | 196701866 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE STRASBOURG (ENSA) (STRASBOURG), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE TOULOUSE | 193101508 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE TOULOUSE (ENSA) (TOULOUSE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE DE VERSAILLES | 197804123 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE DE VERSAILLES (ENSA) (VERSAILLES), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE ET DE PAYSAGE DE BORDEAUX | 193301991 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE ET DE PAYSAGE DE BORDEAUX (ENSA) (TALENCE), active, 7384 |
| ECOLE NATIONALE SUPERIEURE D ARCHITECTURE ET DE PAYSAGE DE LILLE | 195903372 | ECOLE NATIONALE SUPERIEURE D'ARCHITECTURE ET DE PAYSAGE DE LILLE (ENSA) (VILLENEUVE-D'ASCQ), active, 7384 |
