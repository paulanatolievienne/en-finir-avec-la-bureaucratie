---
entite: EPCMPP
bloc: identite
nom_officiel: Cité de la musique - Philharmonie de Paris
sigle: EPCMPP
siren: 391718970
categorie_juridique: 4110
statut_juridique: Établissement public national à caractère industriel et commercial
tutelle:
  - Ministère de la culture
texte_fondateur: Décret n° 2015-1178 du 24 septembre 2015 relatif à l'établissement public de la Cité de la musique - Philharmonie de Paris
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000031218307
annee_creation: 2015
siege: Paris
site_officiel: https://philharmoniedeparis.fr/fr
perimetre: inclus
perimetre_motif: Opérateur de l'État (EPIC) rattaché au programme 131 « Création » de la mission Culture, listé dans les données du PLF 2027 sur les opérateurs.
rattachement:
sources:
  - nom_officiel, siren, site_officiel, siege, texte_fondateur: https://lannuaire.service-public.gouv.fr/gouvernement/e66f9143-2e78-41c7-a0ea-3654be3740b5
  - nom_officiel, siren, site_officiel, siege, texte_fondateur: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id=%22e66f9143-2e78-41c7-a0ea-3654be3740b5%22
  - nom_officiel, statut_juridique, siren, siege: https://philharmoniedeparis.fr/fr/institution/mentions-legales
  - statut_juridique, annee_creation: https://philharmoniedeparis.fr/fr/institution/missions-et-projet-educatif
  - siren, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/391718970
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/39171897000026
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=391718970
  - sigle, tutelle, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-liste-d-operateurs-par-programme-et-ministere/table/?q=Philharmonie
  - sigle, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/table/?q=Philharmonie
---

## Notes

- **nom_officiel** : nom donné par l'annuaire de l'administration et par les mentions légales du site (« Cité de la musique - Philharmonie de Paris »). Le titre du décret de 2015 et la liste des opérateurs du PLF 2027 parlent de l'« établissement public de la Cité de la musique - Philharmonie de Paris » ; Sirene enregistre la dénomination « LA CITE DE LA MUSIQUE - PHILHARMONIE DE PARIS ».
- **sigle** : « EPCMPP » est le sigle qui précède le nom de l'opérateur dans les données du PLF 2027 (colonne « nom_categorie » : « EPCMPP - Etablissement public de la Cité de la musique - Philharmonie de Paris »). Le site de l'établissement n'emploie pas de sigle.
- **categorie_juridique** : l'avis de situation Sirene (page 1) donne « 4110 - Établissement public national à caractère industriel ou commercial doté d'un comptable public ».
- **texte_fondateur** : Légifrance refuse l'accès automatique (403), et le serveur des données ouvertes de la DILA (echanges.dila.gouv.fr) refusait la connexion le 22/12/2026. Les métadonnées du texte ont été lues dans les données ouvertes de la DILA, dans une extraction de l'archive LEGI globale déjà présente sur la machine de travail (fichier `LEGITEXT000031218798.xml`, dossier `JORFTEXT000031218307`) : « Décret n° 2015-1178 du 24 septembre 2015 relatif à l'établissement public de la Cité de la musique - Philharmonie de Paris », NOR MCCB1515135D, JORF n° 0222 du 25 septembre 2015, en vigueur depuis le 1er octobre 2015. Le lien Légifrance est formé avec l'identifiant JORFTEXT000031218307, celui que cite aussi l'annuaire de l'administration (« Missions et organisation de la Cité de la musique - Philharmonie de Paris (décret) »). Les articles du décret n'ont pas pu être lus dans cette extraction.
- **tutelle** : faute d'avoir pu lire l'article du décret qui la fixe, la tutelle est celle qu'indique la liste des opérateurs du PLF 2027 (colonne « Ministère » : « Culture », mission Culture, programme 131 « Création »). L'annuaire de l'administration ne la précise pas.
- **statut_juridique, annee_creation** : la page « Missions et projet éducatif » du site indique : « Établissement public à caractère industriel et commercial (EPIC) créé par un décret du 24 septembre 2015 ». La même page précise que l'établissement « exerce ses missions dans la continuité de celles qu'assurait la Cité de la musique depuis sa création ». Sirene donne pour le même SIREN une entreprise active depuis le 05/01/1993 : c'est la date d'immatriculation de l'unité légale, antérieure au décret de 2015, et elle n'est pas reprise comme année de création.
- **siege** : 221 avenue Jean-Jaurès, 75019 Paris (annuaire de l'administration, mentions légales, Sirene).
