---
entite: SOLIDEOA
bloc: identite
nom_officiel: Société de livraison des ouvrages olympiques Alpes 2030
sigle: SOLIDEO Alpes 2030
siren: 941636342
categorie_juridique: 4110
statut_juridique: Établissement public national à caractère industriel et commercial
tutelle:
  - Ministre chargé des sports
  - Ministre chargé de l'urbanisme
  - Ministre chargé du budget
texte_fondateur: Décret n° 2025-119 du 10 février 2025 portant création de l'établissement public Société de livraison des ouvrages olympiques Alpes 2030, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000051154357
annee_creation: 2025
siege: Marseille
site_officiel: https://www.solideo-2030.com/
perimetre: inclus
perimetre_motif: Opérateur de l'État (EPIC) rattaché au programme 385 « Jeux olympiques et paralympiques d'hiver 2030 », listé dans le jaune « Opérateurs de l'État » du PLF 2027.
rattachement:
sources:
  - nom_officiel, sigle, statut_juridique, tutelle, texte_fondateur, annee_creation, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000051154357
  - site_officiel: https://www.solideo-2030.com/a-propos/qui-sommes-nous/
  - siren, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/941636342
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=941636342
  - siren, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/94163634200011
  - statut_juridique, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-liste-d-operateurs-par-programme-et-ministere/
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- **Texte fondateur** : lu dans les données ouvertes de la DILA, archive `Freemium_jorf_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/JORF/), texte JORFTEXT000051154357 : « Décret n° 2025-119 du 10 février 2025 portant création de l'établissement public Société de livraison des ouvrages olympiques Alpes 2030 » (NOR ATDL2433027D, JORF n° 0036 du 12 février 2025). Article 1er (JORFARTI000051154368) : « Il est créé un établissement public national à caractère industriel et commercial dénommé « Société de livraison des ouvrages olympiques Alpes 2030 » (SOLIDEO Alpes 2030). Cet établissement est placé sous la tutelle conjointe des ministres chargés des sports, de l'urbanisme et du budget. Le siège de l'établissement est fixé à Marseille. » Ce texte donne `nom_officiel`, `sigle`, `statut_juridique`, `tutelle`, `siege` et `annee_creation` (2025). Légifrance refuse l'accès automatique (403) : le lien est formé avec l'identifiant lu dans le fichier.
- Dans l'archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), la version consolidée du décret (LEGITEXT000051154886) donne l'article 1er (LEGIARTI000051154897) « en vigueur » depuis le 13 février 2025. D'autres articles du décret, dont l'article 4, y ont été modifiés depuis ; je ne les ai pas utilisés.
- **siren, categorie_juridique** : Sirene (API recherche-entreprises et avis de situation Sirene du siège, SIRET 941 636 342 00011) donne « SOCIETE DE LIVRAISON DES OUVRAGES OLYMPIQUES ALPES 2030 », sigle « SOLIDEO ALPES 2030 », catégorie juridique « 4110 - Établissement public national à caractère industriel ou commercial doté d'un comptable public », siège à Marseille (13002), unité active. Sirene donne le 10/02/2025 comme date de création, c'est-à-dire la date du décret.
- **perimetre** : la liste des opérateurs du PLF 2027 (data.economie.gouv.fr) donne, pour la catégorie « SOLIDEO Alpes 2030 », l'opérateur « Société de livraison des ouvrages olympiques Alpes 2030 », SIREN 941636342, statut « EPIC », programme 385 « Jeux olympiques et paralympiques d'hiver 2030 », ministère « Sports, jeunesse et vie associative ». Le jeu de données des emplois des opérateurs du PLF 2027 donne 73 emplois sous plafond pour 2027 sur la même ligne.
- **site_officiel** : la page « Qui sommes-nous ? » du site indique que la « Solideo Alpes 2030 » a été créée « par décret du 10 février 2025 » et renvoie au décret sur Légifrance (JORFTEXT000051154357), le texte fondateur de cette fiche. L'annuaire de l'administration n'a pas de fiche pour cet établissement (recherche par nom et par SIRET).
- **rattachement** : vide. L'établissement est une personne morale propre et ne fait double emploi avec aucune autre ligne de `data/entites.json` (aucune autre ligne ne porte le nom « SOLIDEO » ni « Société de livraison des ouvrages olympiques »).
