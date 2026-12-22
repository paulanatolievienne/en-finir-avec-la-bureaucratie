---
entite: ANCT
bloc: identite
nom_officiel: Agence nationale de la cohésion des territoires
sigle: ANCT
siren: 130026032
categorie_juridique: 7389
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre chargé de l'aménagement du territoire
  - Ministre chargé des collectivités territoriales
  - Ministre chargé de la politique de la ville
texte_fondateur: Code général des collectivités territoriales, art. L. 1231-1 à L. 1233-3 et R. 1231-1 et suivants (création par la loi n° 2019-753 du 22 juillet 2019)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038804528
annee_creation: 2019
siege: Paris
site_officiel: https://agence-cohesion-territoires.gouv.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 112 « Impulsion et coordination de la politique d'aménagement du territoire », listé dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038804528
  - tutelle: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000039395250
  - annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000038799829
  - siren, sigle, categorie_juridique, statut_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13002603200016
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/130026032
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=130026032
  - site_officiel, siege: https://lannuaire.service-public.gouv.fr/gouvernement/da837b24-afa7-46ab-b56a-427dd4bcc159
  - site_officiel, siege: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=siret%3D%2213002603200016%22&limit=2
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-operateurs-emplois-des-operateurs/records?where=search(%22coh%C3%A9sion%20des%20territoires%22)&limit=5
---

## Notes

- **Textes lus dans les données ouvertes de la DILA** (Légifrance refuse l'accès automatique) : archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/) ; aucune nouvelle version des articles L. 1231-1 et R. 1231-1 dans les archives LEGI quotidiennes publiées du 8 au 21 décembre 2026. Les liens Légifrance des sources sont formés avec les identifiants lus dans ces fichiers.
  - **nom_officiel, texte_fondateur** : Code général des collectivités territoriales (LEGITEXT000006070633), article L. 1231-1, identifiant LEGIARTI000038804528, en vigueur depuis le 24 juillet 2019 : « L'Agence nationale de la cohésion des territoires est une institution nationale publique, créée sous la forme d'un établissement public de l'Etat. » Les articles L. 1231-2 à L. 1233-3 et R. 1231-1 et suivants du même code complètent ce statut.
  - **tutelle** : CGCT, article R. 1231-1, identifiant LEGIARTI000039395250, en vigueur depuis le 20 novembre 2019 : « L'Agence nationale de la cohésion des territoires est placée sous la tutelle des ministres chargés de l'aménagement du territoire, des collectivités territoriales et de la politique de la ville. »
  - **annee_creation** : loi n° 2019-753 du 22 juillet 2019 portant création d'une Agence nationale de la cohésion des territoires, identifiant JORFTEXT000038799829 (version consolidée LEGITEXT000038800213), NOR TERX1827055L, publiée au Journal officiel le 23 juillet 2019. Son article 14 (LEGIARTI000038800242) prévoit la dissolution de l'Établissement public d'aménagement et de restructuration des espaces commerciaux et artisanaux « au plus tard le 1er janvier 2020 », avec transfert de ses biens, droits et obligations à l'agence. L'annuaire de l'administration indique que l'agence « est née le 1er janvier 2020 » de la fusion du Commissariat général à l'égalité des territoires, de l'Epareca et de l'Agence du numérique : 2019 est l'année de la loi de création, 2020 celle du début de l'activité.
- **statut_juridique** : le CGCT (art. L. 1231-1) dit « établissement public de l'Etat » sans préciser son caractère ; la valeur retenue est le libellé de la catégorie juridique Sirene (7389).
- **siren, sigle, categorie_juridique, statut_juridique, siege** : lus sur l'avis de situation Sirene du siège (SIRET 13002603200016) : dénomination « AGENCE NATIONALE DE LA COHESION DES TERRITOIRES », sigle « ANCT », catégorie juridique « 7389 - Établissement public national à caractère administratif », siège au 20 avenue de Ségur, 75007 Paris, entreprise « active depuis le 22/07/2019 ». L'API Recherche d'entreprises donne le même SIREN, la nature juridique 7389 et une unité active (`etat_administratif` = A). La page annuaire-entreprises.data.gouv.fr/entreprise/130026032 m'a renvoyé une protection anti-robot ; je ne l'ai pas contournée.
- **site_officiel, siege** : l'annuaire de l'administration donne le site https://agence-cohesion-territoires.gouv.fr/ et l'adresse 20 avenue de Ségur, 75007 Paris.
- **perimetre** : le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs » (data.economie.gouv.fr) contient la ligne « ANCT - Agence nationale de la cohésion des territoires », mission « Cohésion des territoires », programme 112 « Impulsion et coordination de la politique d'aménagement du territoire », ministère « Aménagement du territoire et de la décentralisation », 333 emplois sous plafond au PLF 2027. Sur la page du jeu de données, rechercher « ANCT ».
