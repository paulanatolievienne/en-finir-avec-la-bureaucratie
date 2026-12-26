---
entite: UAA
bloc: identite
nom_officiel: Université d'Artois
sigle:
siren: 196244016
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP), université
tutelle: introuvable
texte_fondateur: Décret n° 91-1160 du 7 novembre 1991 portant création et organisation provisoire de l'université d'Artois, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000355616
annee_creation:
siege: Arras
site_officiel: https://www.univ-artois.fr/
perimetre: inclus
perimetre_motif: Établissement public national d'enseignement supérieur, inscrit sur la liste des universités du code de l'éducation (art. D. 711-1, 5°, « Artois ») et parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/e166377e-4c43-4c85-88f2-867e1ed15a7b
  - nom_officiel, siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22e166377e-4c43-4c85-88f2-867e1ed15a7b%22&limit=1
  - nom_officiel, statut_juridique, texte_fondateur, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000355616
  - nom_officiel, statut_juridique, texte_fondateur, siege: https://www.univ-artois.fr/sites/default/files/2026-07/Statuts%20UA%202026_0.pdf
  - nom_officiel, statut_juridique, siege: https://www.univ-artois.fr/luniversite/informations-generales
  - statut_juridique, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051247194
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/196244016
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=196244016
  - siren, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/19624401600016
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D196244016
---

## Notes

- **texte_fondateur** : lu dans les données ouvertes de la DILA (bases LEGI et JORF, état au 8 novembre 2026), Légifrance refusant l'accès automatique. Décret n° 91-1160 du 7 novembre 1991 (JORFTEXT000000355616), art. 1er : « Il est créé un établissement public à caractère scientifique, culturel et professionnel qui prend le nom d'université d'Artois dont le siège est à Arras. » Un rectificatif a paru au Journal officiel du 4 janvier 1992 (JORFTEXT000000537783).
- **annee_creation** : laissée vide, car les sources divergent. Le décret de création est du 7 novembre 1991, et les statuts de l'université s'y réfèrent (art. 1er, p. 4 du PDF) ; la page « Informations générales » du site de l'université indique « Depuis sa création en 1992 ». L'article 11 du décret fixe au 1er octobre 1992 le transfert des biens des antennes d'Arras, Béthune et Lens des universités Lille-I et Lille-III.
- **statut_juridique** : décret de 1991, art. 1er, statuts de l'université, art. 1er, et code de l'éducation, art. D. 711-1 (LEGIARTI000051247194, en vigueur depuis le 1er mars 2025), qui classe Artois parmi les EPSCP ayant le statut d'université.
- **nom_officiel** : l'annuaire ajoute la ville au nom (« Université d'Artois - Arras ») ; le nom retenu est celui du décret.
- **sigle** : laissé vide, ni l'annuaire, ni Sirene, ni le décret n'en donnent.
- **tutelle : introuvable.** Le décret de 1991 et les statuts de l'université ne désignent pas d'autorité de tutelle de l'établissement, et sa page de l'annuaire de l'administration n'en indique pas. L'article D. 711-1 du code de l'éducation le range parmi les universités sans mentionner de tutelle. Le PLF 2027 donne un rattachement budgétaire au ministère chargé de l'enseignement supérieur, qui n'est pas repris ici comme une tutelle.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383, « Établissement public national à caractère scientifique culturel et professionnel ». Sirene donne le 7 novembre 1991 comme date de début d'activité ; cette date n'est pas reprise pour l'année de création. La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient le SIREN de l'établissement, sous le libellé « UNIVERSITE D ARTOIS », statut « EPSCP », catégorie « Universités et assimilés », programme 150, ministère « Enseignement supérieur, recherche et espace ». La catégorie a sa propre fiche (UNIVERSI) ; l'établissement ne figure pas sous un autre identifiant de la liste.
