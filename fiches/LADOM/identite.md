---
entite: LADOM
bloc: identite
nom_officiel: Agence de l'outre-mer pour la mobilité
sigle: LADOM
siren: 130021959
categorie_juridique: 7389
statut_juridique: Établissement public administratif de l'État
tutelle:
  - Ministre chargé de l'outre-mer
  - Ministre chargé du budget
texte_fondateur: Code des transports, art. L. 1803-10 à L. 1803-16 (créés par l'article 4 de la loi n° 2015-1268 du 14 octobre 2015 d'actualisation du droit des outre-mer) et art. R. 1803-17
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048839093
annee_creation: 2015
siege: Paris
site_officiel: https://ladom.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 138 « Emploi outre-mer », listé dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, statut_juridique, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048839093
  - tutelle, siege, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000045877959
  - nom_officiel, texte_fondateur, annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000031311177
  - siren, sigle, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/13002195900015
  - siren, sigle: https://annuaire-entreprises.data.gouv.fr/entreprise/130021959
  - siren, sigle, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=130021959
  - site_officiel, siren: https://lannuaire.service-public.gouv.fr/gouvernement/a0c5d72c-185f-4193-9073-9ad95be02082
  - site_officiel, siren: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22a0c5d72c-185f-4193-9073-9ad95be02082%22
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-operateurs-emplois-des-operateurs/records?where=search(%22LADOM%22)&limit=5
---

## Notes

- **Textes lus dans les données ouvertes de la DILA** (Légifrance refuse l'accès automatique) ; les liens Légifrance des sources sont formés avec les identifiants lus dans ces fichiers. Archive `Freemium_legi_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/LEGI/) :
  - Code des transports (LEGITEXT000023086525), article L. 1803-10, version en vigueur depuis le 31 décembre 2023 (LEGIARTI000048839093) : « L'Agence de l'outre-mer pour la mobilité est un établissement public de l'Etat à caractère administratif. Elle a pour missions de : […] ». Les versions précédentes (LEGIARTI000031316047, du 16 octobre 2015 ; LEGIARTI000041473363, du 30 décembre 2019) portent la même première phrase. Article L. 1803-11 (LEGIARTI000031316049, en vigueur depuis le 16 octobre 2015) : l'agence « est administrée par un conseil d'administration et dirigée par un directeur général nommé par décret ».
  - Code des transports, article R. 1803-17 (LEGIARTI000045877959, en vigueur depuis le 9 juin 2022) : « L'Agence de l'outre-mer pour la mobilité, mentionnée aux articles L. 1803-10 à L. 1803-16, […] est placée sous la tutelle conjointe du ministre chargé de l'outre-mer et du ministre chargé du budget. Son siège est situé à Paris ou en tout autre lieu choisi par le conseil d'administration en accord avec les autorités de tutelle. »
  - Loi n° 2015-1268 du 14 octobre 2015 d'actualisation du droit des outre-mer (JORFTEXT000031311177, NOR OMEX1505701L, JORF n° 0239 du 15 octobre 2015, p. 19069), version consolidée LEGITEXT000031314591. Article 4 (LEGIARTI000031314646) : « A créé les dispositions suivantes : - Code des transports Sct. Section 2 : L'Agence de l'outre-mer pour la mobilité, Art. L1803-10 […] Art. L1803-16 ». Article 6 (LEGIARTI000031314650, en vigueur depuis le 16 octobre 2015) : à la date d'effet de la dissolution de la société d'État dite « Agence de l'outre-mer pour la mobilité » régie par les statuts approuvés par arrêté du 21 juillet 2006, ses salariés sont employés par l'établissement public et ses biens, droits et obligations lui sont transférés.
  - Archives quotidiennes LEGI du 08/11/2026 au 21/12/2026 (`LEGI_20261108-210452` à `LEGI_20261221-220843`) parcourues : aucune ne contient les articles LEGIARTI000048839093, LEGIARTI000045877959 ni LEGIARTI000031316049, qui n'ont donc pas été modifiés depuis l'archive globale.
- **annee_creation** : 2015, année de la loi qui crée l'établissement public. Sirene indique une unité légale « active depuis le 14/10/2015 », date de la loi. L'établissement public a succédé à une société d'État du même nom (ancienne Agence nationale pour l'insertion et la promotion des travailleurs d'outre-mer) : l'arrêté du 21 juillet 2006 relatif à ses statuts (JORFTEXT000000269155, version consolidée LEGITEXT000021973606, lu dans la même archive LEGI) est marqué « ABROGE » depuis le 15 novembre 2015 par l'arrêté du 9 novembre 2015, art. 2. Dans Sirene, cette société porte le SIREN 642006589 (« LADOM », catégorie 5510, unité cessée) ; un autre SIREN, 130020191 (« AGENCE DE L'OUTRE MER POUR LA MOBILITE (LADOM) », catégorie 7120, unité cessée), y figure aussi. Ces deux unités ne sont pas celles de l'établissement public actuel.
- **texte_fondateur** : l'annuaire de l'administration renvoie, sous « Statut de LADOM », à l'arrêté du 21 juillet 2006 (LEGITEXT000021973606), qui est abrogé ; la fiche retient le code des transports, qui fixe le statut en vigueur.
- **siren** : lu dans l'API Recherche d'entreprises (nom « AGENCE DE L'OUTRE-MER POUR LA MOBILITE (LADOM) », nature juridique 7389, état administratif A, siège 13002195900015) et sur l'avis de situation Sirene (« 7389 - Établissement public national à caractère administratif »). L'annuaire de l'administration donne le même SIREN. La page de l'Annuaire des entreprises est formée avec ce SIREN (règle 4) ; elle a refusé mon accès automatique (redirection sans contenu), je ne l'ai donc pas lue moi-même.
- **siege** : Paris, d'après l'article R. 1803-17 et l'adresse du siège dans Sirene (« 27 RUE OUDINOT 75007 PARIS »), identique à celle de l'annuaire de l'administration.
- **sigle** : Sirene écrit « LADOM », l'annuaire de l'administration « Ladom ».
- **site_officiel** : donné par l'annuaire de l'administration. Je n'ai pas pu ouvrir https://ladom.fr/ moi-même (le certificat du site n'a pas été accepté par mon outil).
- La liste des entités contient aussi `LADOM-2` (« L'Agence de l'Outre-mer pour la mobilité », issue de l'annuaire de l'administration, id a0c5d72c-185f-4193-9073-9ad95be02082) : c'est la même entité que celle-ci, dont cette fiche reprend la page d'annuaire.
