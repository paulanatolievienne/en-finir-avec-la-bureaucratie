---
entite: ENSTA
bloc: identite
nom_officiel: École nationale supérieure de techniques avancées
sigle: ENSTA
siren: 197500036
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel, constitué sous la forme d'un grand établissement
tutelle:
  - Ministre de la défense
texte_fondateur: Code de la défense, art. R. 3411-29 à R. 3411-55
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000050698947
annee_creation: 1741
siege: Palaiseau
site_officiel: https://www.ensta.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 144 « Environnement et prospective de la politique de défense », listé dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, statut_juridique, tutelle, texte_fondateur, siege: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000050698947
  - siren, sigle, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/19750003600029
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/197500036
  - siren, sigle, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=ecole%20nationale%20superieure%20de%20techniques%20avancees
  - nom_officiel, sigle, statut_juridique, annee_creation, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/871bb0ed-d0f9-4581-b8e0-79c77baad1c9
  - statut_juridique, texte_fondateur, siege, site_officiel: https://www.ensta.fr/mentions-legales
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- Texte fondateur lu dans les données ouvertes de la DILA (archive LEGI, Freemium_legi_global_20261108-140000.tar.gz), code de la défense (LEGITEXT000006071307), article R. 3411-29, identifiant LEGIARTI000050698947, version en vigueur depuis le 1er janvier 2025 : « L'Ecole nationale supérieure de techniques avancées est un établissement public à caractère scientifique, culturel et professionnel, placé sous la tutelle du ministre de la défense, constitué sous la forme d'un grand établissement au sens de l'article L. 717-1 du code de l'éducation. Son siège est fixé à Palaiseau. Elle comprend un site à Brest. » Les archives LEGI quotidiennes publiées du 8 novembre au 21 décembre 2026 ne contiennent aucune nouvelle version de cet article. Les mentions légales du site de l'école indiquent que son organisation est définie par les articles R. 3411-29 à R. 3411-55 du code de la défense.
- Cette rédaction est issue du décret n° 2024-1081 du 29 novembre 2024 relatif à l'Ecole nationale supérieure de techniques avancées et au conseil supérieur de l'armement (NOR ARMD2428149D, JORF n° 0283 du 30 novembre 2024), lu dans les données ouvertes de la DILA (archive JORF, Freemium_jorf_global_20261108-140000.tar.gz), identifiant JORFTEXT000050685388 (https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000050685388). Son article 24 dispose que « L'Ecole nationale supérieure de techniques avancées se substitue, pour l'ensemble de ses missions à l'Ecole nationale supérieure de techniques avancées Bretagne », dont les biens, droits et obligations lui sont transférés ; son article 31 abroge la section du code de la défense consacrée à l'ENSTA Bretagne ; son article 34 fixe l'entrée en vigueur au 1er janvier 2025. La liste des entités contient une ligne distincte ENSTA-BRETAGNE pour l'établissement absorbé ; Sirene donne son unité légale (SIREN 192901254) comme cessée.
- tutelle : la fiche reprend la formulation de l'article R. 3411-29 (« ministre de la défense ») ; les mentions légales du site et l'annuaire de l'administration parlent du ministre (ou ministère) des Armées, la tutelle étant exercée par la Délégation générale pour l'armement selon les mentions légales.
- annee_creation : 1741 est l'année donnée par l'annuaire de l'administration (« Créée en 1741 sous l'appellation « École des ingénieurs-constructeurs de vaisseaux royaux » ») ; c'est l'origine historique de l'école et non la date d'un texte lu. Le code de la défense ne donne pas de date de création. Sirene indique une entreprise active depuis le 1er octobre 1994 : c'est une date d'immatriculation, non retenue. L'établissement sous sa forme actuelle, issu de la fusion avec l'ENSTA Bretagne, existe depuis le 1er janvier 2025 (décret n° 2024-1081, art. 34).
- categorie_juridique : l'avis de situation Sirene (PDF, page 1) affiche « 7383 - Établissement public national à caractère scientifique culturel et professionnel » et le sigle ENSTA ; l'API Recherche d'entreprises donne nature_juridique 7383, etat_administratif A et le siège à Palaiseau (SIRET 19750003600029).
- La page de l'Annuaire des entreprises n'a pas pu être ouverte par un accès automatique (page de protection anti-robot) ; les mêmes informations ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation Sirene.
- L'article R. 3411-29 précise aussi que l'école est « établissement-composante de l'Institut polytechnique de Paris » (ligne IPP de la liste des entités) au sens de l'ordonnance n° 2018-1131 du 12 décembre 2018 ; elle garde sa propre personnalité morale et sa tutelle ministérielle, d'où un champ rattachement laissé vide.
- perimetre : la ligne « ENSTA - Ecole nationale supérieure de techniques avancées » figure dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs » (mission « Défense », programme 144, ministère « Armées et anciens combattants », 364 emplois sous plafond en PLF 2027).
