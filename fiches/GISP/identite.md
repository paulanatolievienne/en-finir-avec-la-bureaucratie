---
entite: GISP
bloc: identite
nom_officiel: Groupe des instituts du service public
sigle: G-ISP
siren: 101134013
categorie_juridique: 7384
statut_juridique: Établissement public de l'État à caractère administratif
tutelle:
  - Premier ministre
texte_fondateur: Décret n° 2026-27 du 26 janvier 2026 relatif à l'établissement public « Groupe des instituts du service public », art. 1er et 26
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053407445
annee_creation: 2026
siege: Lille
site_officiel: introuvable
perimetre: inclus
perimetre_motif: Opérateur de l'État (EPA) rattaché au programme 148 « Fonction publique », listé dans le jaune « Opérateurs de l'État » du PLF 2027.
rattachement:
sources:
  - nom_officiel, sigle, statut_juridique, tutelle, texte_fondateur, annee_creation, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053407445
  - nom_officiel, sigle, siren, categorie_juridique, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/101134013
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=101134013
  - categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/10113401300016
  - siren, statut_juridique, perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-liste-d-operateurs-par-programme-et-ministere/table/?q=101134013
  - siren, statut_juridique, perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D101134013
---

## Notes

- **Texte fondateur** : lu dans les données ouvertes de la DILA, archive `Freemium_jorf_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/JORF/), texte JORFTEXT000053407445 : « Décret n° 2026-27 du 26 janvier 2026 relatif à l'établissement public « Groupe des instituts du service public » », JORF n° 0023 du 28 janvier 2026, NOR CPPF2533450D. Légifrance refuse l'accès automatique (403) : le lien Légifrance est formé avec cet identifiant.
  - Version consolidée vérifiée dans les archives quotidiennes LEGI `LEGI_20261201-220211` et `LEGI_20261209-215857` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), texte LEGITEXT000053408239 : état « VIGUEUR », « DERNIERE_MODIFICATION » 2026-02-01, aucune modification postérieure à l'entrée en vigueur.
  - Art. 1er (JORFARTI000053407459) : « Le Groupe des instituts du service public est un établissement public de l'Etat à caractère administratif placé sous la tutelle du Premier ministre. Son siège est situé à Lille. Il comprend les instituts du service public de Bastia, Lille, Lyon, Metz, Nanterre et Nantes. » (source de `statut_juridique`, `tutelle` et `siege`).
  - Art. 26 (JORFARTI000053407494) : « Le présent décret entre en vigueur le 1er février 2026, à l'exception de l'article 25. » (source de `annee_creation`).
  - Art. 25 (JORFARTI000053407472) : « Les instituts régionaux d'administration sont dissous le 1er janvier 2027 » ; leurs biens, droits et obligations sont transférés au Groupe à cette date.
- **sigle** : la notice du décret écrit « Groupe des instituts du service public (G-ISP) » ; Sirene donne le sigle « G-ISP ».
- **annee_creation** : 2026, date d'entrée en vigueur du décret (1er février 2026). Sirene donne aussi le 1er février 2026 comme date de création de l'unité légale.
- **tutelle** : celle de l'art. 1er du décret. Le décret confie par ailleurs au « ministre chargé de la fonction publique » l'approbation des délibérations du conseil d'administration (art. 11). La liste des opérateurs du PLF 2027 rattache l'établissement, pour le budget, au ministère « Action et comptes publics », programme 148 « Fonction publique », mission « Transformation et fonction publiques ».
- **siren, categorie_juridique** : Sirene, unité légale 101134013 « GROUPE DES INSTITUTS DU SERVICE PUBLIC (G-ISP) », active, nature juridique 7384 ; l'avis de situation Sirene (SIRET du siège 10113401300016, à la date du 22/12/2026) affiche « 7384 - Autre établissement public national d'enseignement ». Siège Sirene : 49 rue Jean Jaurès, 59000 Lille. La page annuaire-entreprises.data.gouv.fr a refusé mon accès automatique : je l'ai formée avec le SIREN lu dans l'API, sans la lire.
- **site_officiel : introuvable.** Aucune page de l'annuaire de l'administration (recherche « Groupe des instituts », « G-ISP » dans api-lannuaire.service-public.fr) ; le décret ne donne pas de site ; les pages d'accueil des sites des IRA de Lille, Nantes, Metz et Bastia annoncent la création du Groupe sans donner l'adresse d'un site propre.
- **perimetre** : la liste « PLF 2027 – Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient la ligne « Groupe des instituts du service public (G-ISP) », SIREN 101134013, statut « EPA », programme 148.
- Les cinq instituts régionaux d'administration (Bastia, Lille, Lyon, Metz, Nantes) figurent sous leur propre identifiant dans `data/entites.json` (IRA-BASTIA, IRA-LILLE, IRA-LYON, IRA-METZ, IRA-NANTES) ; d'après l'art. 25 du décret, ils sont dissous au 1er janvier 2027 au profit du Groupe.
