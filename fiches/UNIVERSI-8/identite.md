---
entite: UNIVERSI-8
bloc: identite
nom_officiel: Université d'Orléans
sigle:
siren: 194508552
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP), sous statut d'université
tutelle: introuvable
texte_fondateur: Décret n° 70-1174 du 17 décembre 1970, art. 1 (érection en établissement public) ; Code de l'éducation, art. D. 711-1 (statut actuel)
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000051247210
annee_creation:
siege: Orléans
site_officiel: https://www.univ-orleans.fr/fr
perimetre: inclus
perimetre_motif: Établissement public national d'enseignement supérieur, inscrit parmi les universités à l'article D. 711-1 du code de l'éducation (I, 46°, « Orléans ») et parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/286d2785-66b1-46a7-92ce-0052509cde20
  - nom_officiel, siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22286d2785-66b1-46a7-92ce-0052509cde20%22&limit=1
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/194508552
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=194508552
  - siren, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/19450855200016
  - texte_fondateur: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000051247210
  - texte_fondateur, statut_juridique, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051247194
  - statut_juridique, siege: https://hceres.fr/sites/default/files/media/publications/rapports_evaluations/pdf/C2023-EV-0450855K-DEE-ETAB230023463-RD.pdf
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D194508552
---

## Notes

- Légifrance refuse l'accès automatique : textes lus dans les données ouvertes de la DILA (archives LEGI, Freemium_legi_global_20261108-140000, et JORF), état au 8 novembre 2026.
- **texte_fondateur** : décret n° 66-235 du 14 avril 1966 « constituant une université à Orléans » (JORFTEXT000000870246, JO du 19 avril 1966) ; les données ouvertes n'en donnent que l'intitulé. Le décret n° 70-1174 du 17 décembre 1970, article 1 (LEGIARTI000051247210, en vigueur depuis le 1er mars 2025), érige l'université d'Orléans en établissement public à caractère scientifique et culturel à compter du 1er janvier 1971. Le code de l'éducation, article D. 711-1, I, 46° (LEGIARTI000051247194, en vigueur depuis le 1er mars 2025), cite « Orléans » parmi les universités.
- **annee_creation** : laissée vide, car les sources divergent. Le décret constituant l'université est de 1966 ; le décret de 1970 l'érige en établissement public au 1er janvier 1971, date que le rapport d'évaluation du Hcéres (p. 6) donne comme date de création. Le site de l'université (https://www.univ-orleans.fr/fr/univ/universite/decouvrir/lhistoire-de-luo) la dit fondée en 1306, fermée en 1793 et rétablie « au milieu des années 1960 ». Sirene indique une entreprise active depuis le 1er février 1983 : cette date n'est pas reprise.
- **statut_juridique** : l'article D. 711-1 applique « le statut d'université » aux « établissements publics à caractère scientifique, culturel et professionnel » qu'il énumère ; le rapport du Hcéres (p. 6) donne le même statut.
- **tutelle : introuvable.** Aucun des textes lus (décret n° 70-1174 ; code de l'éducation, art. D. 711-1, L. 711-1 et L. 711-8) ne nomme le ministre de tutelle de l'université, et ses statuts de 2023 n'en désignent pas. L'annuaire de l'administration n'indique pas de tutelle. Le projet annuel de performances 2027 de la mission « Recherche et enseignement supérieur » dit des universités qu'elles « sont soumis[es] à la tutelle de l'État » (p. 117), sans nommer de ministre ; il parle ailleurs, à propos des effectifs d'étudiants, d'« établissements publics sous tutelle du MESRE, principalement à l'université » (p. 84), sans désigner cet établissement. Le code de l'éducation, article L. 711-8 (LEGIARTI000038902708), fait état du contrôle de légalité exercé par le recteur de région académique, chancelier des universités. Le PLF 2027 donne un rattachement budgétaire au ministère « Enseignement supérieur, recherche et espace », qui n'est pas repris ici comme une tutelle.
- **siege** : le rapport du Hcéres (p. 6) situe le siège « au Château de la Source à Orléans » ; l'annuaire et Sirene donnent la même adresse.
- **sigle** : laissé vide, ni l'annuaire, ni Sirene n'en donnent.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383. La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » contient le SIREN 194508552, sous le libellé « UNIVERSITE D'ORLEANS », statut « EPSCP », catégorie « Universités et assimilés », programme 150. La catégorie a sa propre fiche (UNIVERSI) ; l'établissement ne figure pas sous un autre identifiant de la liste.
