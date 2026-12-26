---
entite: PN-CALANQUES
bloc: identite
nom_officiel: Parc national des Calanques
sigle:
siren: 130016793
categorie_juridique: 7385
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre chargé de la protection de la nature
texte_fondateur: Décret n° 2012-507 du 18 avril 2012, art. 23
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000025709304
annee_creation: 2012
siege: Marseille
site_officiel: https://www.calanques-parcnational.fr/fr
perimetre: inclus
perimetre_motif: Établissement public national selon le décret qui régit le parc (art. 23), inscrit parmi les opérateurs de l'État du PLF 2027 (catégorie « Parcs nationaux », programme 113).
rattachement:
sources:
  - nom_officiel, statut_juridique, texte_fondateur, annee_creation, siege, perimetre: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000025709304
  - tutelle: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000034101517
  - nom_officiel, site_officiel, siege: https://lannuaire.service-public.gouv.fr/gouvernement/c5611760-d3db-47a1-9d17-b5713bf9acef
  - nom_officiel, site_officiel, siege: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22c5611760-d3db-47a1-9d17-b5713bf9acef%22&limit=1
  - nom_officiel: https://www.calanques-parcnational.fr/fr
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/130016793
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=130016793
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13001679300023
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D130016793
---

## Notes

- **texte_fondateur** : lu dans les données ouvertes de la DILA (base LEGI, état au 8 novembre 2026), Légifrance refusant l'accès automatique. Décret n° 2012-507 du 18 avril 2012 créant le Parc national des Calanques, art. 23 (LEGIARTI000025709304, en vigueur depuis le 20 avril 2012) : « Un établissement public national à caractère administratif est créé pour assurer la gestion et l'aménagement du Parc national des Calanques. Il a son siège à Marseille, dans le département des Bouches-du-Rhône. »
- **annee_creation** : 2012, année du décret n° 2012-507. Sirene donne la même année (entreprise active depuis le 18 avril 2012, avis de situation, p. 1).
- **statut_juridique** : mots de l'article 23 cité ci-dessus.
- **tutelle** : code de l'environnement, art. R. 331-22, I (LEGIARTI000034101517, en vigueur depuis le 1er mars 2017), lu dans les données ouvertes de la DILA (base LEGI) : « L'établissement public du parc national est placé sous la tutelle du ministre chargé de la protection de la nature. »
- **siege** : 141 avenue du Prado, Marseille (8e), dans l'annuaire et Sirene ; le décret de 2012 donne aussi Marseille.
- **nom_officiel** : nom du décret et de l'annuaire. Sirene écrit « ETABLISSEMENT PUBLIC DU PARC NATIONAL DES CALANQUES ».
- **sigle** : laissé vide, l'annuaire et Sirene n'en donnent pas.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie « 7385 - Autre établissement public national administratif à compétence territoriale limitée » (avis de situation, p. 1). La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » contient le SIREN de l'établissement, sous le libellé « PARC NATIONAL LES CALANQUES ». Statut « EPA », catégorie « Parcs nationaux », programme 113. La catégorie a sa propre fiche (PARCSNAT), qui regroupe onze établissements ; celui-ci ne figure pas sous un autre identifiant de la liste.
