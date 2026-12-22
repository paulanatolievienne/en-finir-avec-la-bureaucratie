---
entite: ECOLEPOL
bloc: identite
nom_officiel: École polytechnique
sigle:
siren: 199115684
categorie_juridique: 7383
statut_juridique: Établissement public de l'État, soumis aux dispositions applicables aux établissements publics à caractère scientifique, culturel et professionnel constitués sous la forme d'un grand établissement
tutelle:
  - Ministre de la défense
texte_fondateur: Code de l'éducation, art. L. 755-1 ; décret n° 2026-1081 du 25 novembre 2026 relatif à l'organisation et au régime administratif et financier de l'Ecole polytechnique, art. 1er
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143761
annee_creation: 1794
siege: Palaiseau
site_officiel: https://www.polytechnique.edu
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 144 (mission Défense), listé dans les données « Opérateurs » du PLF 2027.
rattachement: IPP
sources:
  - nom_officiel, statut_juridique, tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054702120
  - nom_officiel, statut_juridique, texte_fondateur, siege, rattachement: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143761
  - nom_officiel, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/4b02f0cb-5a43-4aea-ab3f-22a2173cdf3c
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=199115684
  - siren, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/199115684
  - siren, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/19911568400011
  - annee_creation: https://www.polytechnique.edu/ecole/histoire
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- texte_fondateur, statut_juridique et tutelle : lu dans les données ouvertes de la DILA (archive LEGI, export global `Freemium_legi_global_20261108-140000.tar.gz` et mises à jour quotidiennes jusqu'à `LEGI_20261221-220843.tar.gz`).
  - Code de l'éducation (LEGITEXT000006071191), art. L. 755-1 (LEGIARTI000054702120, en vigueur depuis le 19 août 2026) : « L'Ecole polytechnique constitue un établissement public de l'Etat jouissant de la personnalité morale et de l'autonomie pédagogique et scientifique, administrative et financière et placé sous la tutelle du ministre de la défense ».
  - Décret n° 2026-1081 du 25 novembre 2026 relatif à l'organisation et au régime administratif et financier de l'Ecole polytechnique (JORFTEXT000055143761, NOR ARMD2626573D, publié le 26 novembre 2026, en vigueur le 27 novembre 2026), art. 1er (LEGIARTI000055145424) : l'École est « un établissement public auquel s'appliquent les dispositions relatives aux établissements publics à caractère scientifique, culturel et professionnel constitués sous la forme d'un grand établissement au sens de l'article L. 717-1 du code de l'éducation ». Son siège est fixé à Palaiseau.
  - Ce décret abroge, par son article 49, le décret n° 2015-1176 du 24 septembre 2015 (JORFTEXT000031218194), qui avait le même objet. La page de l'annuaire de l'administration, mise à jour le 3 décembre 2026, renvoie encore au décret de 2015.
  - L'article L. 3411-1 du code de la défense (LEGIARTI000006540195) renvoie aux articles L. 675-1 et L. 755-1 à L. 755-3 du code de l'éducation pour les missions et l'organisation de l'École.
- tutelle : la fiche reprend le texte de l'article L. 755-1 (« ministre de la défense »). Le décret de 2026 a été pris sur le rapport de la « ministre des armées et des anciens combattants » (visas), et le PLF 2027 rattache l'opérateur au ministère « Armées et anciens combattants ».
- rattachement : l'article 1er du décret de 2026 précise que l'École « est un établissement-composante de l'Institut polytechnique de Paris » (identifiant IPP dans la liste). Elle garde sa personnalité morale et son propre SIREN.
- categorie_juridique : l'avis de situation Sirene du siège (SIRET 19911568400011), page 1, donne « 7383 - Établissement public national à caractère scientifique culturel et professionnel ». L'unité est active (`etat_administratif` = A). Les données Sirene (SIREN, catégorie, siège route de Saclay à Palaiseau) ont été lues dans l'API recherche-entreprises ; la page de l'Annuaire des entreprises est formée avec le SIREN lu, comme le prévoit le guide, car elle renvoyait une boucle de redirection à l'outil de lecture automatique.
- annee_creation : 1794, d'après la page « Histoire » du site de l'École (« L'École polytechnique fut créée en 1794 »). Sirene donne le 22 février 1976 comme date de création de l'unité légale et le 1er mars 1983 pour l'établissement siège : ce sont des dates d'immatriculation, pas de création de l'École. Le texte qui a créé l'École en 1794 n'a pas été ouvert.
- sigle : aucun sigle officiel dans les textes lus. Le PLF 2027 désigne l'opérateur sous le libellé « X - Ecole polytechnique » ; le champ est laissé vide.
- perimetre : la ligne « X - Ecole polytechnique » du jeu de données PLF 2027 (mission Défense, programme 144, ministère « Armées et anciens combattants ») donne 2 694 emplois sous plafond.
