---
entite: ENAC
bloc: identite
nom_officiel: École nationale de l'aviation civile
sigle: ENAC
siren: 193112562
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel, constitué en grand établissement (art. L. 717-1 du code de l'éducation)
tutelle:
  - Ministre chargé de l'aviation civile
texte_fondateur: Décret n° 2018-249 du 5 avril 2018 relatif à l'Ecole nationale de l'aviation civile, art. 1
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000036775449
annee_creation: introuvable
siege: Toulouse
site_officiel: https://www.enac.fr/fr
perimetre: inclus
perimetre_motif: Opérateur de l'État rattaché au programme 613 « Soutien aux prestations de l'aviation civile » (budget annexe), listé dans le jaune « Opérateurs de l'État » du PLF 2027.
rattachement:
sources:
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/193112562
  - siren, categorie_juridique, sigle: https://recherche-entreprises.api.gouv.fr/search?q=ecole%20nationale%20de%20l%27aviation%20civile
  - siren, categorie_juridique, sigle: https://api-avis-situation-sirene.insee.fr/identification/pdf/19311256200015
  - nom_officiel, sigle, site_officiel, siege: https://lannuaire.service-public.gouv.fr/gouvernement/6f7b068e-e603-4c52-9091-c598d5861619
  - nom_officiel, sigle, site_officiel, siege: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%226f7b068e-e603-4c52-9091-c598d5861619%22
  - sigle, statut_juridique, tutelle, texte_fondateur, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000036775449
  - nom_officiel, statut_juridique, texte_fondateur, siege: https://www.enac.fr/sites/default/files/2026-12/r%C3%A8glement%20int%C3%A9rieur%20ENAC%20CA%2027%20novembre%202026.pdf
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-operateurs-emplois-des-operateurs/records?where=search(%22aviation%20civile%22)
---

## Notes

- Texte fondateur lu dans les données ouvertes de la DILA (archive JORF, Freemium_jorf_global_20261108-140000.tar.gz), identifiant JORFTEXT000036775449 : « Décret n° 2018-249 du 5 avril 2018 relatif à l'Ecole nationale de l'aviation civile » (NOR TRAA1633940D), publié au Journal officiel du 7 avril 2018. L'article 1 (JORFARTI000036775470) dit : « L'Ecole nationale de l'aviation civile (ENAC) est un établissement public à caractère scientifique, culturel et professionnel placé sous la tutelle du ministre chargé de l'aviation civile, constitué en grand établissement au sens de l'article L. 717-1 du code de l'éducation. […] Le siège de l'école est fixé à Toulouse. » Ce décret a remplacé le décret n° 2007-651 du 30 avril 2007 portant statut de l'Ecole nationale de l'aviation civile (JORFTEXT000000276933), que la même archive indique « totalement abrogé (décret n° 2018-249 du 5 avril 2018) ».
- Le décret est cité comme « modifié » par des textes ultérieurs (par exemple le décret n° 2024-1108 du 2 décembre 2024). La version lue est celle publiée au Journal officiel ; le règlement intérieur de l'ENAC approuvé par le conseil d'administration le 27 novembre 2026 (préambule, p. 3 du PDF) reprend le même statut (« établissement public à caractère scientifique, culturel et professionnel – Grand Etablissement »), le même décret statutaire et le même siège (Toulouse). Il désigne la tutelle comme le « Ministre chargé des transports », comme les mentions légales du site (https://www.enac.fr/fr/mentions-legales) ; la fiche reprend la formulation du décret.
- categorie_juridique : l'avis de situation Sirene (PDF) affiche « 7383 - Établissement public national à caractère scientifique culturel et professionnel » ; l'API Recherche d'entreprises donne nature_juridique 7383 et etat_administratif A.
- annee_creation : introuvable. Le décret de 2018 et le décret de 2007 qu'il abroge (lus dans l'archive JORF de la DILA) fixent le statut de l'école mais ne donnent pas sa date de création. La page « L'histoire de l'ENAC » du site de l'école (https://www.enac.fr/fr/lhistoire-de-lenac) indique que l'ENAC s'installe à Orly « dès 1948, mais officiellement à partir de l'été 1949 » : c'est une date d'installation, pas un texte de création, et elle n'est donc pas reprise. Sirene donne le 1er janvier 1982 comme date de création de l'unité légale : c'est une date d'immatriculation, non retenue. La page de l'annuaire de l'administration ne donne pas de date de création.
- L'histoire publiée par l'école indique que l'ENAC et le Service d'exploitation de la formation aéronautique (SEFA) ont fusionné le 1er janvier 2011.
- perimetre : la ligne « ENAC - Ecole nationale de l'aviation civile » figure dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs » (programme 613, budget annexe, mission « Contrôle et exploitation aériens », ministère « Transports », 787 emplois sous plafond en PLF 2027).
- La liste des entités contient aussi la ligne ENAC-2 (« École nationale de l'aviation civile », issue de l'annuaire de l'administration, identifiant 6f7b068e-e603-4c52-9091-c598d5861619) : c'est la même entité que cette fiche.
- La page lisible de l'Annuaire des entreprises n'a pas pu être ouverte par un accès automatique (redirections en boucle) ; les mêmes informations (SIREN 193112562, sigle ENAC, catégorie 7383) ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation Sirene.
