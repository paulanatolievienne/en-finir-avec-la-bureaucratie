---
entite: UNIVERSI-15
bloc: identite
nom_officiel: Université de Toulouse
sigle:
siren: 938271392
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP) expérimental
tutelle:
  - Ministre chargé de l'enseignement supérieur
texte_fondateur: Décret n° 2024-1156 du 4 décembre 2024 portant création de l'Université de Toulouse et approbation de ses statuts, art. 1
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000050738390
annee_creation: 2024
siege: Toulouse
site_officiel: https://www.utoulouse.fr/
perimetre: inclus
perimetre_motif: Établissement public d'enseignement supérieur créé par le décret n° 2024-1156 du 4 décembre 2024 et placé sous la tutelle du ministre chargé de l'enseignement supérieur ; l'« Université de Toulouse » figure parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, siege: https://lannuaire.service-public.gouv.fr/gouvernement/96d42f91-76ee-4896-bae2-5c0d5b99c0ee
  - nom_officiel, siege: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%2296d42f91-76ee-4896-bae2-5c0d5b99c0ee%22&limit=1
  - nom_officiel, statut_juridique, texte_fondateur, annee_creation, perimetre: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000050738390
  - nom_officiel, statut_juridique, tutelle, texte_fondateur, annee_creation, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000050732896
  - tutelle, perimetre: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000050738392
  - site_officiel: https://www.utoulouse.fr/fr/mentions-legales
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/938271392
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=938271392
  - siren, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/93827139200012
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D193113842
---

## Notes

- Légifrance refuse l'accès automatique : textes lus dans les données ouvertes de la DILA (bases LEGI et JORF, état au 8 novembre 2026).
- **texte_fondateur** : décret n° 2024-1156 du 4 décembre 2024 (JORFTEXT000050732896, JO du 5 décembre 2024), article 1 (LEGIARTI000050738390, en vigueur depuis le 6 décembre 2024) : « Est créée l'Université de Toulouse, établissement public à caractère scientifique, culturel et professionnel expérimental au sens de l'article 1er de l'ordonnance du 12 décembre 2018 ». L'École d'ingénieurs de Purpan, association déclarée, en est un établissement-composante.
- **annee_creation** : 2024, année du décret ; l'établissement est créé le lendemain de sa publication et se substitue à l'université Toulouse-III à compter du 1er janvier 2025 (notice du décret). Le site de l'université date sa création du 1er janvier 2025. Sirene indique une entreprise active depuis le 6 décembre 2024.
- **tutelle** : article 2 du décret (LEGIARTI000050738392, en vigueur) : « placé sous la tutelle du ministre chargé de l'enseignement supérieur ». Le recteur de la région académique d'Occitanie assure le contrôle administratif et budgétaire.
- **siege** : Toulouse, selon les statuts annexés au décret (art. 1), l'annuaire et Sirene.
- **site_officiel** : adresse lue dans les mentions légales du site de l'université. L'annuaire donne une page de l'ancien site, https://www.univ-tlse3.fr/comprendre-l-universite/projet-detablissement-public-experimental.
- **sigle** : laissé vide ; ni le décret, ni l'annuaire, ni Sirene n'en donnent. Le site de l'université emploie « UT ».
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383, « Établissement public national à caractère scientifique culturel et professionnel ». La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient le libellé « Université de Toulouse », statut « EPSCP », catégorie « Universités et assimilés », programme 150, mais avec le SIREN 193113842. Ce SIREN est celui de l'université Toulouse-III, unité fermée dans Sirene le 1er janvier 2025 ; le SIREN 938271392 n'y figure pas.
- **Autres lignes de la liste** : l'université Toulouse-III, à laquelle l'établissement se substitue (art. 3 du décret, LEGIARTI000050738394), y figure sous l'identifiant UT-III. La communauté d'universités et établissements de Toulouse (SIREN 130021322 dans le PLF 2027), qui a aussi porté le nom « Université de Toulouse », est une autre personne morale (identifiant CUFTM-PYRENEES). La catégorie « Universités et assimilés » a sa propre fiche (UNIVERSI).
