---
entite: ANTAI
bloc: identite
nom_officiel: Agence nationale de traitement automatisé des infractions
sigle: ANTAI
siren: 130014541
categorie_juridique: 7389
statut_juridique: Établissement public administratif de l'État
tutelle:
  - Ministre de l'intérieur
texte_fondateur: Décret n° 2011-348 du 29 mars 2011 portant création de l'Agence nationale de traitement automatisé des infractions, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000023791865
annee_creation: 2011
siege: Rennes
site_officiel: https://www.antai.gouv.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 753 « Contrôle et modernisation de la politique de la circulation et du stationnement routiers », listé dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, statut_juridique, tutelle, texte_fondateur, annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000023791865
  - nom_officiel, statut_juridique, tutelle, texte_fondateur, annee_creation: https://www.legifrance.gouv.fr/loda/id/LEGITEXT000023793055
  - siren, sigle, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13001454100010
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/130014541
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=130014541
  - site_officiel, texte_fondateur: https://lannuaire.service-public.gouv.fr/gouvernement/4b5e336d-feca-471b-86bd-8634e79e78b0
  - site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%224b5e336d-feca-471b-86bd-8634e79e78b0%22
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-operateurs-emplois-des-operateurs/records?where=search(%22ANTAI%22)&limit=5
---

## Notes

- **Texte lu dans les données ouvertes de la DILA** (Légifrance refuse l'accès automatique) ; les liens Légifrance des sources sont formés avec les identifiants lus dans ces fichiers.
  - Archive JORF `Freemium_jorf_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/JORF/), identifiant JORFTEXT000023791865 : « Décret n° 2011-348 du 29 mars 2011 portant création de l'Agence nationale de traitement automatisé des infractions », nature DECRET, numéro 2011-348, NOR IOCA1103057D, publié au JORF n° 0076 du 31 mars 2011 (p. 5602). Article 1 (JORFARTI000023791879) : « Il est créé, sous le nom d'Agence nationale de traitement automatisé des infractions, un établissement public administratif de l'Etat placé sous la tutelle du ministre de l'intérieur. Son siège est fixé par arrêté du ministre de l'intérieur. »
  - Archive LEGI `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), version consolidée LEGITEXT000023793055 : l'article 1 (LEGIARTI000023793069) est en vigueur depuis le 1er avril 2011, sans modification, dans les mêmes termes. Archives quotidiennes LEGI du 08/11/2026 au 21/12/2026 (`LEGI_20261108-210452` à `LEGI_20261221-220843`) parcourues : aucune ne modifie ce texte.
- **annee_creation** : 2011, année du décret de création. Sirene indique une unité légale « active depuis le 29/03/2011 », date qui coïncide avec celle du décret.
- **siege** : le décret renvoie à un arrêté du ministre de l'intérieur, que je n'ai pas lu. La commune retenue est celle de l'adresse du siège dans Sirene (avis de situation, établissement siège 130 014 541 00010 : « 2 allée Ermengarde d'Anjou, 35000 Rennes »). L'annuaire de l'administration ne donne qu'une adresse postale à Rennes (Cedex 9).
- **siren** : lu dans l'API Recherche d'entreprises (nom « AGENCE NATIONALE DE TRAITEMENT AUTOMATISE DES INFRACTIONS (ANTAI) », nature juridique 7389, état administratif A, siège 13001454100010) et sur l'avis de situation Sirene. La page de l'Annuaire des entreprises est formée avec ce SIREN (règle 4) ; elle a refusé mon accès automatique (protection anti-robots), je ne l'ai donc pas lue moi-même.
- **tutelle** : le décret dit « ministre de l'intérieur » ; l'annuaire de l'administration indique aussi une création « sous la tutelle du ministère de l'Intérieur ».
- La liste des entités contient aussi `ANTAI-2` (même nom, issu de l'annuaire de l'administration, id 4b5e336d-feca-471b-86bd-8634e79e78b0) : c'est la même entité que celle-ci, dont cette fiche reprend la page d'annuaire.
