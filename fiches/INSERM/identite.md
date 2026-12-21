---
entite: INSERM
bloc: identite
nom_officiel: Institut national de la santé et de la recherche médicale
sigle: INSERM
siren: 180036048
categorie_juridique: 7389
statut_juridique: Établissement public national à caractère scientifique et technologique
tutelle:
  - Ministre chargé de la recherche
  - Ministre chargé de la santé
texte_fondateur: Code de la recherche, art. R. 324-1 (partie réglementaire, livre III, titre II, chapitre IV)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048770402
annee_creation: 1964
siege: Paris
site_officiel: https://www.inserm.fr/
perimetre: inclus
perimetre_motif: L'article R. 324-1 du code de la recherche qualifie l'INSERM d'établissement public national à caractère scientifique et technologique.
rattachement:
sources:
  - nom_officiel, sigle, statut_juridique, tutelle, texte_fondateur, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048770402
  - nom_officiel, sigle, siren, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/1e47ce3a-d896-4c50-83e3-b3a83c943636
  - annee_creation, statut_juridique: https://www.inserm.fr/nous-connaitre/inserm-en-coup-oeil/
  - siren, sigle, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=institut%20national%20de%20la%20sante%20et%20de%20la%20recherche%20medicale
  - siren, sigle, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/18003604800015
---

## Notes

- texte_fondateur, statut_juridique, tutelle : lu dans les données ouvertes de la DILA (archive Freemium_legi_global_20261108-140000, code de la recherche LEGITEXT000006071190), article R. 324-1 du code de la recherche, identifiant LEGIARTI000048770402, en vigueur depuis le 1er janvier 2024 : « L'Institut national de la santé et de la recherche médicale (INSERM) est un établissement public national à caractère scientifique et technologique. Il est placé sous la tutelle conjointe du ministre chargé de la recherche et du ministre chargé de la santé. » Les archives quotidiennes LEGI publiées du 8 novembre au 21 décembre 2026 ne contiennent aucune modification de cet article. Les articles R. 324-1 à R. 324-23 du même chapitre fixent l'organisation et le fonctionnement de l'institut.
- Ces articles ont été créés par le décret n° 2023-1321 du 27 décembre 2023 portant partie réglementaire du code de la recherche (JORFTEXT000048709359). Son article 9 abroge, au 1er janvier 2024, le décret n° 83-975 du 10 novembre 1983 relatif à l'organisation et au fonctionnement de l'institut national de la santé et de la recherche médicale (LEGITEXT000006064285, état « ABROGE » dans la même archive). C'est ce décret abrogé que cite encore l'annuaire de l'administration, sous « Textes de loi et références ».
- annee_creation : la page « L'Inserm en un coup d'œil » du site de l'institut indique « Créé en 1964 ». Le texte de création de 1964 n'a pas été retrouvé dans les données ouvertes consultées. La date du 1er janvier 1968 donnée par Sirene (« Entreprise active depuis le 01/01/1968 ») concerne l'unité légale, pas la création de l'institut.
- categorie_juridique : l'avis de situation Sirene du siège (SIRET 18003604800015), page 1, donne « 7389 - Établissement public national à caractère administratif ». Le code de la recherche qualifie l'institut d'établissement public à caractère scientifique et technologique : le code Sirene est repris tel quel, et statut_juridique suit le code de la recherche. L'unité est active (etat_administratif « A » dans l'API Sirene).
- siren : la page de l'Annuaire des entreprises (annuaire-entreprises.data.gouv.fr) a refusé l'accès automatique ; le SIREN se lit sur l'avis de situation Sirene et sur la page de l'annuaire de l'administration.
- siege : 101 rue de Tolbiac, 75013 Paris (annuaire de l'administration et API Sirene).
- La liste des entités contient aussi INSERM-2, ligne de l'annuaire de l'administration qui désigne le même institut (même page de l'annuaire, 1e47ce3a-d896-4c50-83e3-b3a83c943636).
