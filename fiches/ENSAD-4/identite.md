---
entite: ENSAD-4
bloc: identite
nom_officiel: École nationale supérieure des arts décoratifs
sigle: Ensad
siren: 197534704
categorie_juridique: 7384
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre chargé de la culture
texte_fondateur: Décret n° 98-981 du 30 octobre 1998 portant statut de l'Ecole nationale supérieure des arts décoratifs, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/id/LEGITEXT000005626861
annee_creation: 1766
siege: Paris
site_officiel: https://www.ensad.fr/fr
perimetre: doublon
perimetre_motif: Même établissement (SIREN 197534704) que la ligne ENSAD de la liste, issue du PLF 2027 ; l'annuaire de l'administration le présente sous un nom différent, à la même adresse et avec le même SIREN.
rattachement: ENSAD
sources:
  - nom_officiel, statut_juridique, tutelle, texte_fondateur, siege: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000051038567
  - nom_officiel, texte_fondateur: https://www.legifrance.gouv.fr/loda/id/LEGITEXT000005626861
  - annee_creation, nom_officiel: https://www.ensad.fr/fr/histoire-0
  - sigle, siege, site_officiel, perimetre: https://lannuaire.service-public.gouv.fr/gouvernement/aaec1ff1-7f4d-4b4e-9113-bf491d22bd7c
  - sigle, siren, siege, site_officiel, perimetre, rattachement: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22aaec1ff1-7f4d-4b4e-9113-bf491d22bd7c%22&limit=1
  - nom_officiel, siren, categorie_juridique, siege, perimetre, rattachement: https://api-avis-situation-sirene.insee.fr/identification/pdf/19753470400014
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=197534704
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/197534704
  - siren, perimetre, rattachement: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D197534704
---

## Notes

- **perimetre, rattachement** : la ligne ENSAD de la liste (« Ecole nationale supérieure des arts décoratifs », PLF 2027) désigne le même établissement. Le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » donne à cet opérateur le SIREN 197534704, qui est aussi celui de la page de l'annuaire à l'origine de la présente ligne et celui de Sirene.
- **nom_officiel** : nom donné par le décret, Sirene, le PLF 2027 et le site de l'école. L'annuaire de l'administration écrit « École nationale supérieure d'art et de design - Paris ».
- **sigle** : « Ensad » selon l'annuaire, « ENSAD » selon Sirene. Le même sigle sert aux écoles nationales supérieures d'art et de design de Limoges et de Nancy, qui sont des établissements distincts (SIREN 180092397 et 180092371).
- **texte_fondateur** : textes lus dans les données ouvertes de la DILA (bases LEGI et JORF, état au 8 novembre 2026), Légifrance refusant l'accès automatique. Décret n° 98-981 du 30 octobre 1998 (JORFTEXT000000208840, version consolidée LEGITEXT000005626861), article 1er (LEGIARTI000051038567, en vigueur depuis le 26 janvier 2025) : « établissement public national à caractère administratif placé sous la tutelle du ministre chargé de la culture. Son siège est à Paris. » Le même article en fait un établissement-composante de l'Université Paris sciences et lettres. Ce décret fixe le statut actuel ; il ne crée pas l'école. Son article 26 (LEGIARTI000006544211) abroge le décret n° 85-787 du 18 juillet 1985 portant organisation administrative et financière de l'école.
- **annee_creation** : 1766, année de fondation donnée par le site de l'école, sous le nom d'École royale gratuite de dessin ; l'ouverture officielle date de 1767 et le nom actuel de 1925, selon la même page. La fiche ENSAD retient la même année. Sirene donne le 1er janvier 1982 comme date de début d'activité ; cette date n'est pas reprise.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7384, « Autre établissement public national d'enseignement » (avis de situation, p. 1). La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
