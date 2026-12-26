---
entite: A-SCIENCES
bloc: identite
nom_officiel: Académie des sciences
sigle:
siren: 130023153
categorie_juridique: 7389
statut_juridique: Personne morale de droit public à statut particulier, placée sous la protection du Président de la République
tutelle: aucun
texte_fondateur: Loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, art. 35
texte_fondateur_url: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000029345561
annee_creation: 1666
siege: Paris
site_officiel: https://www.academie-sciences.fr
perimetre: inclus
perimetre_motif: Personne morale de droit public selon la loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, art. 35.
rattachement:
sources:
  - nom_officiel, statut_juridique, texte_fondateur, perimetre: https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000029345561
  - site_officiel, siege, annee_creation: https://lannuaire.service-public.gouv.fr/institutions-juridictions/6c4d5618-ecef-4351-bbe7-5778f88e7e21
  - site_officiel, siege, annee_creation: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%226c4d5618-ecef-4351-bbe7-5778f88e7e21%22&limit=1
  - siren, categorie_juridique, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/130023153
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=130023153
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13002315300013
  - siren, siege: https://www.academie-sciences.fr/mentions-legales
  - perimetre: https://www.insee.fr/fr/statistiques/fichier/8574832/Liste_ODAC_SD2023.pdf
---

## Notes

- **texte_fondateur** : lu dans les données ouvertes de la DILA (Légifrance refuse l'accès automatique), archive LEGI, état au 8 novembre 2026. Loi de programme n° 2006-450 du 18 avril 2006 pour la recherche, article 35 (LEGIARTI000029345561, en vigueur depuis le 6 août 2014) : l'article donne à l'Institut de France et à cinq académies, dont celle-ci, leur statut actuel. Statuts en vigueur : annexe du décret n° 2025-329 du 11 avril 2025 (LEGITEXT000051455487), dont l'article 1er reprend le même statut.
- **annee_creation** : 1666, donnée par l'annuaire (« Créée par Colbert en 1666 »). Les académies ont été supprimées en août 1793 et les classes de l'Institut ont repris le nom d'académies par l'ordonnance royale du 21 mars 1816 (dates données par le site de l'Académie des beaux-arts, https://www.academiedesbeauxarts.fr/histoire).
- **tutelle : aucun**. Article 36 de la même loi (LEGIARTI000042604690, en vigueur depuis le 1er octobre 2021) : « L'Institut et les académies s'administrent librement. » Leurs décisions entrent en vigueur sans autorisation préalable et leur autonomie financière s'exerce « sous le seul contrôle de la Cour des comptes ». L'article 35 les place sous la protection du Président de la République.
- **statut_juridique** : termes de l'article 35. Sirene classe l'entité sous le code 7389 (établissement public national à caractère administratif).
- **siren** et **categorie_juridique** : API Recherche d'entreprises et avis de situation Sirene (p. 1), unité active, dénomination « ACADEMIE DES SCIENCES », nature juridique 7389, siège à Paris. Sa date de création (2006-04-18) est une date d'enregistrement au répertoire : elle n'est pas reprise dans `annee_creation`.
- **perimetre** : l'Institut de France, que l'académie compose avec quatre autres académies (article 35), a sa propre ligne dans la liste (INSTITUT-2). La loi en fait des personnes morales distinctes et chacune a son SIREN : ce n'est pas un doublon. En outre, la liste des organismes divers d'administration centrale 2023 de l'Insee (p. 7) cite l'entité.
