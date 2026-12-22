---
entite: ENSPOLICE
bloc: identite
nom_officiel: École nationale supérieure de la police
sigle: ENSP
siren: 196901896
categorie_juridique: 7384
statut_juridique: Établissement public national à caractère administratif
tutelle:
  - Ministre de l'intérieur
texte_fondateur: Code de la sécurité intérieure, articles R. 413-1 et R. 413-2
texte_fondateur_url: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048367439
annee_creation: 1988
siege: Saint-Cyr-au-Mont-d'Or
site_officiel: http://www.ensp.interieur.gouv.fr
perimetre: inclus
perimetre_motif: Établissement public national à caractère administratif placé sous la tutelle du ministre de l'intérieur (code de la sécurité intérieure, art. R. 413-1), opérateur de l'État rattaché au programme 176 « Police nationale » dans le jeu de données « PLF 2027 - Opérateurs - Emplois des opérateurs ».
rattachement:
sources:
  - nom_officiel, sigle, statut_juridique, tutelle, texte_fondateur, siege, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048367439
  - annee_creation: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000000872800
  - nom_officiel, sigle, siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/346e6f19-2804-467c-becb-3b14e1fa28dc
  - nom_officiel, siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22346e6f19-2804-467c-becb-3b14e1fa28dc%22
  - siren, sigle, siege: https://annuaire-entreprises.data.gouv.fr/entreprise/196901896
  - siren, sigle, categorie_juridique, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/19690189600015
  - siren, sigle, categorie_juridique, siege: https://recherche-entreprises.api.gouv.fr/search?q=196901896
  - perimetre: https://data.economie.gouv.fr/explore/dataset/plf-2027-operateurs-emplois-des-operateurs/
---

## Notes

- Textes lus dans les données ouvertes de la DILA, archive `Freemium_legi_global_20261108-140000.tar.gz` (LEGI). Les archives incrémentales LEGI publiées jusqu'au 22 décembre 2026 ne modifient ni l'un ni l'autre article :
  - Code de la sécurité intérieure (LEGITEXT000025503132), partie réglementaire, livre IV, titre Ier, chapitre III, section 1 « Ecole nationale supérieure de la police ». L'article R. 413-1 (LEGIARTI000048367439, en vigueur depuis le 1er décembre 2023) définit l'école comme « un établissement public national à caractère administratif, chargé d'une mission d'enseignement supérieur et de recherche, doté de la personnalité civile et de l'autonomie financière et placé sous la tutelle du ministre de l'intérieur » et précise : « Son siège est à Saint-Cyr-au-Mont-d'Or. » L'article R. 413-2 (LEGIARTI000048367436) fixe ses missions.
  - Décret n° 88-379 du 20 avril 1988 portant organisation de l'Ecole nationale supérieure de la police (JORFTEXT000000872800, NOR INTC8800116D, abrogé le 1er janvier 2014 par le décret n° 2013-1113 du 4 décembre 2013, qui codifie ces dispositions). La version initiale de son article 1er (LEGIARTI000006456021, en vigueur à partir du 21 avril 1988) dispose : « Il est créé, sous le nom d'Ecole nationale supérieure de la police, un établissement public national à caractère administratif […] ». D'où `annee_creation: 1988`, année de création de l'établissement public.
- L'annuaire de l'administration renvoie au code de la sécurité intérieure par un ancien lien Légifrance vers la version de l'article R. 413-1 en vigueur de 2014 à 2023 (LEGIARTI000028285682). La fiche cite la version en vigueur.
- L'avis de situation Sirene (page 1) donne le code 7384 « Autre établissement public national d'enseignement », le sigle ENSP, le siège au 9 rue Carnot à Saint-Cyr-au-Mont-d'Or et une entreprise active depuis le 16/09/1994. Cette date est celle de Sirene et ne correspond pas à la création de l'établissement. Le statut juridique reprend le texte de l'article R. 413-1.
- La liste des entités écrit le sigle « ENSPolice », la graphie de la ligne du PLF 2027. Le code de la sécurité intérieure, Sirene et l'annuaire de l'administration écrivent « ENSP » (l'annuaire : « Ensp »).
- La page de l'annuaire de l'administration indique aussi que l'école est placée sous la tutelle de la direction centrale du recrutement et de la formation de la police nationale. La fiche retient la tutelle que fixe l'article R. 413-1 (le ministre de l'intérieur).
