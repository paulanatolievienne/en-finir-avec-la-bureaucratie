---
entite: RESEAUCA
bloc: identite
nom_officiel: Réseau Canopé
sigle:
siren: 180043010
categorie_juridique: 7389
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre chargé de l'éducation
texte_fondateur: Code de l'éducation, art. D. 314-70 et suivants (rédaction issue du décret n° 2014-1631 du 26 décembre 2014)
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029994208
annee_creation:
siege: Chasseneuil-du-Poitou
site_officiel: https://www.reseau-canope.fr/
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 214, listé dans le jaune « Opérateurs de l'État » du PLF 2027.
rattachement:
sources:
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/180043010
  - siren, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/18004301001485
  - siren, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=reseau%20canope
  - nom_officiel, statut_juridique, tutelle, texte_fondateur: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029994208
  - nom_officiel, siren, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/44cdc65a-7f28-4e8f-8818-c2593850068b
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-operateurs-emplois-des-operateurs/records?where=search(%22Canop%C3%A9%22)&limit=5
---

## Notes

- **nom_officiel**, **statut_juridique**, **tutelle**, **texte_fondateur** : lu dans les données ouvertes de la DILA, archive LEGI `Freemium_legi_global_20261108-140000.tar.gz` (mises à jour incrémentales appliquées jusqu'à `LEGI_20261221-220843`), code de l'éducation (LEGITEXT000006071191), partie réglementaire, livre III, titre Ier, chapitre IV, section 5 « Le Réseau Canopé » (LEGISCTA000029994218), article D. 314-70 (LEGIARTI000029994208), en vigueur depuis le 1er janvier 2015 : « Un établissement public national à caractère administratif, dénommé "Réseau Canopé", est constitué en réseau de création et d'accompagnement pédagogiques. Il est placé sous la tutelle du ministre chargé de l'éducation. Son siège est fixé par arrêté du même ministre. » Cette rédaction est issue du décret n° 2014-1631 du 26 décembre 2014 relatif à l'organisation administrative, financière et territoriale de l'Etablissement public de création et d'accompagnement pédagogiques dénommé « Réseau Canopé » (JORF n° 0300 du 28 décembre 2014, JORFTEXT000029965540, art. 1 et 2). L'annuaire de l'administration cite la même section du code (« Le Réseau Canopé (Code de l'Éducation) »).
- **annee_creation** : laissé vide. La version antérieure de l'article D. 314-70 (LEGIARTI000006526618, en vigueur du 24 mai 2006 au 1er janvier 2015) disait : « Le Centre national de documentation pédagogique est un établissement public national à caractère administratif, placé sous la tutelle du ministre chargé de l'éducation. » Le décret de 2014 a modifié cet article ; Réseau Canopé garde le SIREN 180043010, pour lequel Sirene indique une date de création au 1er octobre 1956 (date d'immatriculation de l'unité légale, non reprise ici). Les sources lues donnent donc soit 2014-2015 (dénomination et organisation actuelles), soit une date antérieure pour l'établissement lui-même ; je n'ai pas lu le texte qui a créé le Centre national de documentation pédagogique.
- **siren**, **categorie_juridique** : l'avis de situation Sirene (SIRET du siège 18004301001485) donne « RESEAU CANOPE », « 7389 - Établissement public national à caractère administratif », unité active. La page de l'Annuaire des entreprises a renvoyé à mon accès automatique une page de protection anti-robot ; je ne l'ai pas contournée (règle 6). L'adresse est formée avec le SIREN lu dans l'API, comme le prévoit la règle 4.
- **siege** : l'avis de situation Sirene et l'annuaire de l'administration placent le siège à Chasseneuil-du-Poitou (Vienne), site du Futuroscope.
- **site_officiel** : donné par l'annuaire de l'administration. L'accès automatique au site lui-même renvoie une redirection ; je ne l'ai pas forcée.
- **perimetre** : la ligne « Réseau Canopé » figure dans le jeu de données PLF 2027 « Opérateurs – emplois des opérateurs » (mission « Enseignement scolaire », programme 214), avec 1 026 emplois sous plafond prévus au PLF 2027.
