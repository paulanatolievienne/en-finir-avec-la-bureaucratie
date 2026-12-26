---
entite: AB-ARTS
bloc: identite
nom_officiel: Académie des beaux-arts
sigle:
siren: 130023161
categorie_juridique: 7389
statut_juridique: Personne morale de droit public à statut particulier, placée sous la protection du Président de la République
tutelle: aucun
texte_fondateur: Loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, art. 35
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000029345561
annee_creation: 1816
siege: Paris
site_officiel: https://www.academiedesbeauxarts.fr/
perimetre: inclus
perimetre_motif: Personne morale de droit public selon la loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, art. 35.
rattachement:
sources:
  - nom_officiel, statut_juridique, texte_fondateur, perimetre: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000029345561
  - site_officiel, siege: https://lannuaire.service-public.gouv.fr/institutions-juridictions/f0b20788-d118-4317-a3cc-30f3ddb2c319
  - site_officiel, siege: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22f0b20788-d118-4317-a3cc-30f3ddb2c319%22&limit=1
  - siren, categorie_juridique, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/130023161
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=130023161
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13002316100016
  - annee_creation: https://www.academiedesbeauxarts.fr/histoire
  - perimetre: https://www.insee.fr/fr/statistiques/fichier/8574832/Liste_ODAC_SD2023.pdf
---

## Notes

- **texte_fondateur** : lu dans les données ouvertes de la DILA (Légifrance refuse l'accès automatique), archive LEGI, état au 8 novembre 2026. Loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, article 35 (LEGIARTI000029345561, en vigueur depuis le 6 août 2014) : l'article donne à l'Institut de France et à cinq académies, dont celle-ci, leur statut actuel. Statuts en vigueur : annexe du décret n° 2026-142 du 26 février 2026 (LEGITEXT000053601134), dont l'article 1er reprend le même statut ; l'annuaire renvoie encore aux statuts de 2022, abrogés par ce décret.
- **annee_creation** : 1816. Le site de l'académie indique que l'ordonnance royale du 21 mars 1816 « fonde l'Académie des beaux-arts », issue du regroupement d'académies royales plus anciennes (peinture et sculpture, 1648 ; architecture, 1671 ; musique, 1669).
- **tutelle : aucun**. Article 36 de la même loi (LEGIARTI000042604690, en vigueur depuis le 1er octobre 2021) : « L'Institut et les académies s'administrent librement. » Leurs décisions entrent en vigueur sans autorisation préalable et leur autonomie financière s'exerce « sous le seul contrôle de la Cour des comptes ». L'article 35 les place sous la protection du Président de la République.
- **statut_juridique** : termes de l'article 35. Sirene classe l'entité sous le code 7389 (établissement public national à caractère administratif).
- **siren** et **categorie_juridique** : API Recherche d'entreprises et avis de situation Sirene (p. 1), unité active, dénomination « ACADEMIE DES BEAUX-ARTS », nature juridique 7389, siège à Paris. Sa date de création (2006-04-18) est une date d'enregistrement au répertoire : elle n'est pas reprise dans `annee_creation`.
- **perimetre** : l'Institut de France, que l'académie compose avec quatre autres académies (article 35), a sa propre ligne dans la liste (INSTITUT-2). La loi en fait des personnes morales distinctes et chacune a son SIREN : ce n'est pas un doublon. En outre, la liste des organismes divers d'administration centrale 2023 de l'Insee (p. 7) cite l'entité.
