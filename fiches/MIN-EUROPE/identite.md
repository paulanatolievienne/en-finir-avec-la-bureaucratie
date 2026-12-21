---
entite: MIN-EUROPE
bloc: identite
nom_officiel: Ministère de l'Europe et des Affaires étrangères
sigle:
siren: 110006012
categorie_juridique: 7113
statut_juridique: Ministère
tutelle: aucun
texte_fondateur: Décret n° 2025-1013 du 29 octobre 2025 relatif aux attributions du ministre de l'Europe et des affaires étrangères
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457024
annee_creation: 1626
siege: Paris
site_officiel: https://www.diplomatie.gouv.fr/fr/
perimetre: inclus
perimetre_motif: Ministère du Gouvernement, administration centrale de l'État, présent dans l'annuaire de l'administration (rubrique Gouvernement).
rattachement:
sources:
  - nom_officiel, siege, site_officiel, texte_fondateur, perimetre: https://lannuaire.service-public.gouv.fr/gouvernement/ac1a7fdb-50f4-4599-b306-ec06b7250965
  - texte_fondateur: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457024
  - siren, categorie_juridique, statut_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/11000601200014
  - siren, statut_juridique: https://annuaire-entreprises.data.gouv.fr/entreprise/110006012
  - siren, categorie_juridique, statut_juridique: https://recherche-entreprises.api.gouv.fr/search?q=110006012
  - annee_creation: https://www.diplomatie.gouv.fr/fr/le-ministere/lieux-emblematiques
---

## Notes

- siren / categorie_juridique / statut_juridique : Sirene (recherche-entreprises.api.gouv.fr) donne l'unité légale 110006012 « MINISTERE DE L'EUROPE ET DES AFFAIRES ETRANGERES », nature juridique 7113 (Ministère), active (`etat_administratif` = A), siège 37 quai d'Orsay, 75007 Paris. L'avis de situation Sirene (PDF d'une page, SIRET du siège 110 006 012 00014 lu dans la réponse de l'API) affiche « Catégorie juridique : 7113 - Ministère » et « Entreprise active depuis le 23/06/1981 ». Sirene date donc l'unité du 23 juin 1981 : c'est une date d'immatriculation, pas une date de création ; elle n'est pas reprise. Le ministère n'a pas de personnalité morale propre : il relève de l'État. Les ministres délégués ont leurs propres unités Sirene (110006020 pour l'Europe, 110006053 pour le commerce extérieur et l'attractivité) ; elles ne sont pas reprises ici.
- tutelle : « aucun ». Un ministère est une administration centrale de l'État placée sous l'autorité de son ministre, membre du Gouvernement ; il n'est sous la tutelle d'aucune autre entité. Ses attributions sont fixées par le décret cité en texte fondateur.
- texte_fondateur : un ministère n'a pas d'acte de création au sens d'un établissement ; le texte retenu est celui que cite l'annuaire de l'administration, sous l'intitulé « Attributions du ministre de l'Europe et des affaires étrangères (décret) », avec le lien Légifrance https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457024, repris tel quel dans `texte_fondateur_url`. Légifrance refuse l'accès automatique (erreur 403) : texte lu dans les données ouvertes de la DILA, archive Freemium_jorf_global_20261108-140000.tar.gz (https://echanges.dila.gouv.fr/OPENDATA/JORF/), identifiant JORFTEXT000052457024 : « Décret n° 2025-1013 du 29 octobre 2025 relatif aux attributions du ministre de l'Europe et des affaires étrangères », JORF n° 0256 du 30 octobre 2025, texte n° 40, NOR EAEX2529123D. Selon les mêmes données, ce décret vise notamment le décret n° 2012-1511 du 28 décembre 2012, qui fixe l'organisation de l'administration centrale du ministère.
- annee_creation : la page « Lieux emblématiques » du site du ministère indique qu'« une véritable administration est créée en 1626 » ; c'est la seule date de création qu'elle donne, et elle est retenue. La même page indique aussi que « le 1er janvier 1589, un nouveau règlement attribue de façon exclusive le « département » des étrangers à l'un de ces 4 secrétaires d'État » : il s'agit de l'attribution du portefeuille à un secrétaire d'État, pas de la création d'une administration. Le nom actuel du ministère est plus récent ; sa date n'a pas été vérifiée.
- sigle : laissé vide, faute d'avoir trouvé un sigle officiel dans le décret ou dans l'annuaire.
