---
entite: ANFR
bloc: identite
nom_officiel: Agence nationale des fréquences
sigle: ANFR
siren: 180053027
categorie_juridique: 7389
statut_juridique: Établissement public de l'État à caractère administratif
tutelle:
  - Ministre chargé des communications électroniques
texte_fondateur: Code des postes et des communications électroniques, art. L. 43 (et art. R. 20-44-10 pour le rattachement ministériel)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048637372
annee_creation: 1997
siege: Maisons-Alfort
site_officiel: https://www.anfr.fr/accueil
perimetre: inclus
perimetre_motif: Établissement public administratif de l'État (code des postes et des communications électroniques, art. L. 43), opérateur du programme 134 « Développement des entreprises et régulations » dans le jaune « Opérateurs de l'État » du PLF 2027.
rattachement:
sources:
  - nom_officiel, statut_juridique, annee_creation, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048637372
  - tutelle: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006466429
  - nom_officiel, statut_juridique, annee_creation, texte_fondateur, tutelle: https://echanges.dila.gouv.fr/OPENDATA/LEGI/Freemium_legi_global_20261108-140000.tar.gz
  - sigle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/e47af36f-7976-4e59-8b9d-7908d894a16b
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/180053027
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/18005302700017
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=agence%20nationale%20des%20frequences
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- `nom_officiel`, `statut_juridique`, `annee_creation`, `texte_fondateur` : lu dans les données ouvertes de la DILA, archive LEGI `Freemium_legi_global_20261108-140000.tar.gz`, code des postes et des communications électroniques (LEGITEXT000006070987), article L. 43, version en vigueur depuis le 1er janvier 2024 (LEGIARTI000048637372) : « I. – Il est créé, à compter du 1er janvier 1997, une Agence nationale des fréquences, établissement public de l'Etat à caractère administratif. » Les archives LEGI quotidiennes publiées du 8 novembre au 21 décembre 2026 ne contiennent aucune nouvelle version de cet article.
- `tutelle` : même archive, article R. 20-44-10 (LEGIARTI000006466429, en vigueur depuis le 29 mai 2005) : « L'Agence nationale des fréquences est placée auprès du ministre chargé des communications électroniques. » Ce lien Légifrance est aussi celui que donne l'annuaire de l'administration. L'annuaire de l'administration écrit de son côté que l'agence est « placée sous la tutelle du ministère chargé de l'Industrie » ; la liste du projet indique « Économie » (PLF 2027, mission Économie).
- `sigle` : l'annuaire de l'administration donne « ANFR » ; le jaune Opérateurs du PLF 2027 écrit « ANFr » ; Sirene donne le sigle « ANF » et l'enseigne « ANFR » pour l'établissement siège.
- `siren`, `categorie_juridique` : unité légale active, 7389 « Établissement public national à caractère administratif » (avis de situation Sirene du 22/12/2026). Sirene indique une activité depuis le 01/01/1997, date qui coïncide avec celle de l'article L. 43.
- `siege` : 78 avenue du Général-de-Gaulle, Maisons-Alfort (annuaire de l'administration et Sirene).
- `perimetre` : ligne « ANFr - Agence nationale des fréquences », mission Économie, programme 134, 285 emplois sous plafond au PLF 2027 (jeu de données data.economie.gouv.fr ci-dessus).
- La liste des entités contient aussi `ANFR-2` (même nom, issue de l'annuaire de l'administration, identifiant e47af36f-7976-4e59-8b9d-7908d894a16b) : il s'agit de la même entité que celle de cette fiche.
