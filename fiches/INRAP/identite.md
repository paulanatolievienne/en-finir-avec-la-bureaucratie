---
entite: INRAP
bloc: identite
nom_officiel: Institut national de recherches archéologiques préventives
sigle: INRAP
siren: 180092264
categorie_juridique: 7389
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre chargé de la culture
  - Ministre chargé de la recherche
texte_fondateur: Code du patrimoine, art. L. 523-1 et R. 545-24 et suivants
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006845693
annee_creation: 2001
siege: Paris
site_officiel: https://www.inrap.fr
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 175 « Patrimoines », listé dans les emplois des opérateurs du PLF 2027.
rattachement:
sources:
  - statut_juridique, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006845693
  - nom_officiel, tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000024241758
  - annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000221337
  - nom_officiel, sigle, tutelle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/83518a39-e34b-464f-b1ad-f25b27c85988
  - siren, sigle, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=institut%20national%20de%20recherches%20archeologiques%20preventives
  - siren, sigle, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/180092264
  - siren, sigle, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/18009226400225
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- **Textes lus dans les données ouvertes de la DILA** (Légifrance refuse l'accès automatique) : archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/), code du patrimoine (LEGITEXT000006074236), articles en vigueur. Aucune modification de ces articles dans les archives quotidiennes LEGI publiées du 8 novembre au 22 décembre 2026.
  - **statut_juridique, texte_fondateur** : article L. 523-1 (LEGIARTI000006845693, en vigueur depuis le 24 février 2004) : « les diagnostics d'archéologie préventive sont confiés à un établissement public national à caractère administratif […] ».
  - **nom_officiel, tutelle** : article R. 545-24 (LEGIARTI000024241758, en vigueur depuis le 27 mai 2011) : « L'Institut national de recherches archéologiques préventives créé par l'article L. 523-1 est placé sous la tutelle du ministre chargé de la culture et du ministre chargé de la recherche. Son siège est fixé par arrêté conjoint des ministres de tutelle. » Les missions sont précisées à l'article R. 545-25 (LEGIARTI000024241760). L'annuaire de l'administration indique de même une « tutelle conjointe des ministères chargés de la Culture et de la Recherche ».
- **annee_creation** : l'annuaire de l'administration cite, sous « Textes de loi et références », « Création de l'INRAP », avec un lien Légifrance vers le texte JORFTEXT000000221337 ; la fiche donne ce texte sous la forme https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000221337, formée avec cet identifiant. Lu dans les données ouvertes de la DILA (archive `Freemium_jorf_global_20261108-140000.tar.gz` pour l'intitulé, archive LEGI ci-dessus pour les articles) : JORFTEXT000000221337, « Loi n° 2001-44 du 17 janvier 2001 relative à l'archéologie préventive », publiée au JORF n° 15 du 18 janvier 2001 (NOR MCCX9900003L). Son article 4, dans sa version initiale (LEGIARTI000006848832, en vigueur du 18 janvier 2001 au 2 août 2003) : « Les diagnostics et opérations de fouilles d'archéologie préventive sont confiés à un établissement public national à caractère administratif. » Cet article a été abrogé le 24 février 2004, date d'entrée en vigueur de l'article L. 523-1 du code du patrimoine, qui reprend la même disposition. La loi ne donne pas le nom de l'établissement. Sirene indique « Entreprise active depuis le 16/01/2002 » : c'est la date de début d'activité de l'unité légale au répertoire, pas celle du texte de création.
- **siren, categorie_juridique, siege** : l'avis de situation Sirene du siège (SIRET 18009226400225), page 1, donne la catégorie juridique « 7389 - Établissement public national à caractère administratif » ; l'unité est active (`etat_administratif` = A dans l'API). Le siège est au 121 rue d'Alésia, 75014 Paris, d'après Sirene et l'annuaire de l'administration.
- **perimetre** : le jeu de données « PLF 2027 – emplois des opérateurs » (data.economie.gouv.fr) contient la ligne « INRAP - Institut national de recherches archéologiques préventives », mission « Culture », programme 175 « Patrimoines », avec 1 997 emplois sous plafond prévus au PLF 2027.
