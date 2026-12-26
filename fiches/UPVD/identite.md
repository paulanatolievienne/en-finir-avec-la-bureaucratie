---
entite: UPVD
bloc: identite
nom_officiel: Université de Perpignan Via Domitia
sigle: UPVD
siren: 196604375
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP), université
tutelle: introuvable
texte_fondateur: Décret n° 79-149 du 22 février 1979 (« Centre universitaire de Perpignan »)
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000702313
annee_creation: 1979
siege: Perpignan
site_officiel: https://www.univ-perp.fr
perimetre: inclus
perimetre_motif: Établissement public national d'enseignement supérieur, inscrit sur la liste des universités du code de l'éducation (art. D. 711-1, 60°, « Perpignan ») et parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, sigle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/24b059fc-676e-4419-9328-d907deccd29d
  - nom_officiel, sigle, siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%2224b059fc-676e-4419-9328-d907deccd29d%22&limit=1
  - nom_officiel, sigle, statut_juridique, siege: https://www.univ-perp.fr/medias/fichier/statuts-upvd-v151120214_1733209170994-pdf
  - texte_fondateur, annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000702313
  - statut_juridique, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051247194
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/196604375
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=196604375
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/19660437500010
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D196604375
---

## Notes

- **texte_fondateur** : lu dans les données ouvertes de la DILA (bases LEGI et JORF, état au 8 novembre 2026), Légifrance refusant l'accès automatique. Décret n° 79-149 du 22 février 1979, publié au Journal officiel du 24 février 1979 (JORFTEXT000000702313). La fiche reprend l'intitulé affiché par Légifrance (« CENTRE UNIVERSITAIRE DE PERPIGNAN »). La base JORF y ajoute un résumé, que la page publique n'affiche pas : « PORTANT TRANSFORMATION EN UNIVERSITE DU CENTRE UNIVERSITAIRE DE PERPIGNAN ». Le texte des articles n'y figure pas.
- **annee_creation** : 1979, année du décret de transformation en université. L'établissement prolonge le centre universitaire de Perpignan, érigé en établissement public à caractère scientifique et culturel à compter du 1er janvier 1971 par le décret n° 70-1174 du 17 décembre 1970, art. 1er (LEGIARTI000051247210, en vigueur, « Centres universitaires d'Angers, Chambéry, Le Mans, Perpignan, Toulon »). Le site de l'université évoque une université fondée à Perpignan en 1350, supprimée sous la Convention, et un retour de l'enseignement supérieur en 1957. Sirene indique le 1er mars 1983 comme date de début d'activité ; cette date n'est pas reprise.
- **statut_juridique** : statuts de l'université, art. 1er (version du 15 novembre 2024, p. 3 du PDF), et code de l'éducation, art. D. 711-1 (LEGIARTI000051247194, en vigueur depuis le 1er mars 2025), qui classe Perpignan parmi les établissements publics à caractère scientifique, culturel et professionnel ayant le statut d'université.
- **sigle, siege** : statuts, art. 1er (« Son siège est situé à Perpignan », « Son acronyme est « UPVD » ») ; 52 avenue Paul-Alduy selon l'annuaire et Sirene.
- **tutelle : introuvable.** Le résumé du décret de 1979 et les statuts de l'université ne désignent pas d'autorité de tutelle de l'établissement, et sa page de l'annuaire de l'administration n'en indique pas. L'article D. 711-1 du code de l'éducation le range parmi les universités sans mentionner de tutelle. Le PLF 2027 donne un rattachement budgétaire au ministère chargé de l'enseignement supérieur, qui n'est pas repris ici comme une tutelle.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383, « Établissement public national à caractère scientifique culturel et professionnel ». La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient le SIREN de l'établissement, sous le libellé « UNIVERSITE DE PERPIGNAN », statut « EPSCP », catégorie « Universités et assimilés », programme 150, ministère « Enseignement supérieur, recherche et espace ». La catégorie a sa propre fiche (UNIVERSI) ; l'établissement ne figure pas sous un autre identifiant de la liste.
