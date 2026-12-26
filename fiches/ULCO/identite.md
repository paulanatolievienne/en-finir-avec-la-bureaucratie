---
entite: ULCO
bloc: identite
nom_officiel: Université du Littoral Côte d'Opale
sigle: ULCO
siren: 195944038
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP), université
tutelle:
  - Ministère de l'Enseignement supérieur, de la recherche et de l'innovation
texte_fondateur: Décret n° 91-1161 du 7 novembre 1991 portant création et organisation provisoire de l'université du Littoral, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000538668
annee_creation: 1991
siege: Dunkerque
site_officiel: https://www.univ-littoral.fr/
perimetre: inclus
perimetre_motif: Établissement public national d'enseignement supérieur, inscrit sur la liste des universités du code de l'éducation (art. D. 711-1, I, 33°, « Littoral ») et parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, sigle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/68d07cbb-9bb3-4b8a-bda9-29f9328e362a
  - nom_officiel, sigle, siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%2268d07cbb-9bb3-4b8a-bda9-29f9328e362a%22&limit=1
  - texte_fondateur, annee_creation, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000538668
  - nom_officiel, statut_juridique, siege: https://www.univ-littoral.fr/mentions-legales/
  - nom_officiel, sigle, annee_creation: https://www.univ-littoral.fr/universite/decouvrir-lulco/
  - tutelle, sigle, statut_juridique, annee_creation: https://www.hceres.fr/sites/default/files/media/publications/rapports_evaluations/pdf/E2020-EV-0595964M-DEE-ETAB200018488-025803-RD.pdf
  - statut_juridique, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051247194
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/195944038
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=195944038
  - siren, categorie_juridique, nom_officiel, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/19594403800205
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D195944038
---

## Notes

- Légifrance refuse l'accès automatique : textes lus dans les données ouvertes de la DILA (bases LEGI et JORF), état au 8 novembre 2026.
- **texte_fondateur** : décret n° 91-1161 du 7 novembre 1991 (JORFTEXT000000538668), article 1er : « Il est créé un établissement public à caractère scientifique, culturel et professionnel, dont le siège est à Dunkerque, qui prend le nom d'université du Littoral. »
- **nom_officiel** : nom employé par l'université et par Sirene. L'annuaire de l'administration ajoute la ville (« Université du Littoral Côte d'Opale - Dunkerque »). Le décret de 1991 dit « université du Littoral » et le code de l'éducation « Littoral » ; aucun texte modifiant ce nom n'a été trouvé.
- **annee_creation** : 1991, année du décret. Selon le rapport du Hcéres, l'établissement « s'est mis en place à la rentrée 1992 ».
- **tutelle** : le rapport d'évaluation du Hcéres (campagne 2018-2019, p. 5 du PDF) décrit l'université comme un EPSCP « sous tutelle du Mesri », sigle qu'il développe dans la même page ; l'intitulé du ministère est celui de l'époque. Le décret de 1991 et l'article D. 711-1 du code de l'éducation ne désignent pas d'autorité de tutelle.
- **statut_juridique** : décret de 1991, mentions légales du site, et code de l'éducation, art. D. 711-1 (LEGIARTI000051247194, en vigueur depuis le 1er mars 2025), qui classe Littoral parmi les EPSCP ayant le statut d'université.
- **siege** : 1 place de l'Yser, Dunkerque (annuaire et Sirene).
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383, « Établissement public national à caractère scientifique culturel et professionnel ». Sirene donne le 7 novembre 1991 comme date de début d'activité ; cette date n'est pas reprise pour l'année de création. La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient le SIREN de l'établissement, sous le libellé « UNIVERSITE DU LITTORAL », statut « EPSCP », catégorie « Universités et assimilés », programme 150, ministère « Enseignement supérieur, recherche et espace ». L'établissement ne figure pas sous un autre identifiant de la liste des entités.
