---
entite: ISAE
bloc: identite
nom_officiel: Institut supérieur de l'aéronautique et de l'espace
sigle: ISAE
siren: 130004278
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel, constitué sous la forme d'un grand établissement
tutelle:
  - Ministre de la défense
texte_fondateur: Code de la défense, art. R. 3411-1 et suivants (texte de création : décret n° 2007-1384 du 24 septembre 2007)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044286272
annee_creation: 2007
siege: Toulouse
site_officiel: https://www.isae-supaero.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 144 « Environnement et prospective de la politique de défense », listé dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, statut_juridique, tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044286272
  - statut_juridique: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000052219585
  - annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000469118
  - siren, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/130004278
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=institut%20superieur%20aeronautique%20espace
  - siren, sigle, categorie_juridique: https://api-avis-situation-sirene.insee.fr/identification/pdf/13000427800011
  - nom_officiel, sigle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/26d4f5c2-e467-404c-806e-4a1a9527b367
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- **Textes lus dans les données ouvertes de la DILA** (Légifrance refuse l'accès automatique) : archives globales LEGI et JORF (Freemium, https://echanges.dila.gouv.fr/OPENDATA/LEGI/ et https://echanges.dila.gouv.fr/OPENDATA/JORF/), dont les fichiers sont datés des 7 et 8 novembre 2026. Les liens Légifrance des sources sont formés avec les identifiants lus dans ces fichiers.
  - Code de la défense (LEGITEXT000006071307), partie réglementaire, partie 3, livre IV, titre Ier, chapitre Ier, section 1 « Institut supérieur de l'aéronautique et de l'espace », article R. 3411-1 (LEGIARTI000044286272, en vigueur depuis le 1er novembre 2021, modifié par le décret n° 2021-1421 du 29 octobre 2021) : « L'Institut supérieur de l'aéronautique et de l'espace est un établissement public à caractère scientifique, culturel et professionnel, placé sous la tutelle du ministre de la défense, constitué sous la forme d'un grand établissement au sens de l'article L. 717-1 du code de l'éducation. » Les missions et l'organisation suivent aux articles R. 3411-2 et suivants.
  - Code de l'éducation (LEGITEXT000006071191), article D. 711-3 (LEGIARTI000052219585, version du 10 septembre 2025) : la liste des EPSCP auxquels s'applique le statut de grand établissement comprend, au 26°, l'« Institut supérieur de l'aéronautique et de l'espace ».
  - **annee_creation** : décret n° 2007-1384 du 24 septembre 2007 portant création de l'Institut supérieur de l'aéronautique et de l'espace (JORFTEXT000000469118, NOR DEFD0762224D, JORF n° 223 du 26 septembre 2007, p. 15760 à 15764). Son article 35 fixe l'entrée en vigueur au premier jour du mois qui suit la publication, soit le 1er octobre 2007 (date de début de ses articles dans LEGI), et abroge les décrets n° 94-843 et n° 94-845 du 30 septembre 1994 relatifs à l'École nationale supérieure de l'aéronautique et de l'espace et à l'École nationale supérieure d'ingénieurs de constructions aéronautiques. Les articles de ce décret ont été abrogés le 28 novembre 2008 par l'article 3 du décret n° 2008-1219 du 25 novembre 2008, qui les a repris dans le code de la défense : c'est pourquoi `texte_fondateur` renvoie au code de la défense.
  - Le serveur echanges.dila.gouv.fr ne répondait pas le 22 décembre 2026 : je n'ai pas pu parcourir les archives quotidiennes LEGI postérieures au 8 novembre 2026.
- **tutelle** : libellé du texte (« ministre de la défense ») ; le jeu de données du PLF 2027 rattache l'opérateur au ministère « Armées et anciens combattants », mission « Défense », programme 144.
- **siren, categorie_juridique** : Sirene (recherche-entreprises.api.gouv.fr) donne le SIREN 130004278, nature juridique 7383, unité active (`etat_administratif` = A), siège SIRET 13000427800011 à Toulouse. L'avis de situation Sirene affiche « 7383 - Établissement public national à caractère scientifique culturel et professionnel » et le sigle ISAE. La date de début d'activité donnée par Sirene (1er octobre 2007) correspond à l'entrée en vigueur du décret de création. La page annuaire-entreprises.data.gouv.fr m'a été refusée en accès automatique (page de protection) : son adresse est formée avec le SIREN lu dans l'API, comme le prévoit le guide.
- **site_officiel, siege** : la page de l'annuaire de l'administration donne le site https://www.isae-supaero.fr/ et l'adresse 10 avenue Edouard-Belin, 31400 Toulouse. Elle indique aussi que l'établissement est issu de la fusion, en 2007, de SUPAERO et de l'ENSICA. L'annuaire ne donne pas de texte de référence pour cette entité.
- **perimetre** : la ligne « ISAE - Institut supérieur de l'aéronautique et de l'espace » du jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs » (data.economie.gouv.fr) donne 412 emplois sous plafond au PLF 2027.
- L'entité ISAESUPMECA (Institut supérieur de mécanique de Paris) de la liste est un établissement distinct.
