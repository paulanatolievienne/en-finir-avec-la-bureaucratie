---
entite: ENSC-MONTPELLIER
bloc: identite
nom_officiel: École nationale supérieure de chimie de Montpellier
sigle: ENSCM
siren: 193401122
categorie_juridique: 7383
statut_juridique: Établissement public à caractère scientifique, culturel et professionnel (EPSCP), école extérieure aux universités
tutelle:
  - Ministre chargé de l'enseignement supérieur
texte_fondateur: Décret n° 2021-441 du 13 avril 2021 relatif à l'Ecole nationale supérieure de chimie de Montpellier, art. 1 (statut actuel)
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000043370810
annee_creation:
siege: Montpellier
site_officiel: https://www.enscm.fr/fr/
perimetre: inclus
perimetre_motif: Établissement public national d'enseignement supérieur, inscrit sur la liste des instituts et écoles extérieurs aux universités du code de l'éducation (art. D. 711-2, 6°) et parmi les opérateurs de l'État du PLF 2027 (programme 150).
rattachement:
sources:
  - nom_officiel, statut_juridique, texte_fondateur, siege: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000043370810
  - nom_officiel, statut_juridique, perimetre: https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054870622
  - nom_officiel, sigle, statut_juridique, texte_fondateur, siege: https://www.enscm.fr/app/uploads/2021/10/2021-10-07-33-deliberation-approbation-statuts-epscp-enscm.pdf
  - tutelle, sigle, statut_juridique, texte_fondateur: https://www.enscm.fr/app/uploads/2021/08/2021-08-fiche-de-poste-emploi-fonctionnel-dgs.pdf
  - siege, site_officiel: https://lannuaire.service-public.gouv.fr/gouvernement/f83d3474-ee3a-40ba-9af6-608ec0d73544
  - siege, site_officiel: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22f83d3474-ee3a-40ba-9af6-608ec0d73544%22&limit=1
  - siren: https://annuaire-entreprises.data.gouv.fr/entreprise/193401122
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=193401122
  - siren, categorie_juridique, nom_officiel, siege: https://api-avis-situation-sirene.insee.fr/identification/pdf/19340112200026
  - perimetre: https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/plf-2027-liste-d-operateurs-par-programme-et-ministere/records?where=siren%3D193401122
---

## Notes

- Légifrance refuse l'accès automatique : textes lus dans les données ouvertes de la DILA (bases LEGI et JORF), état au 8 novembre 2026.
- **texte_fondateur** : décret n° 2021-441 du 13 avril 2021 (JORFTEXT000043370810, Journal officiel du 15 avril 2021), article 1 : l'école « est transformée en un établissement public à caractère scientifique, culturel et professionnel ». Il fixe le statut actuel d'une école déjà existante et abroge (art. 9) le décret n° 2015-786 du 29 juin 2015 relatif à la même école.
- **annee_creation** : laissée vide, les sources divergent. Le rapport du Hcéres (https://www.hceres.fr/sites/default/files/media/publications/rapports_evaluations/pdf/A2021-EV-0340112M-DEE-ETAB210021011-032704-RD.pdf, p. 6 du PDF) la dit créée en 1889 comme institut de chimie de l'université de Montpellier, devenu école nationale supérieure en 1957. Le préambule des statuts (p. 4 du PDF) la dit « créée en 1957 par transformation de l'Institut de Chimie Universitaire ». L'article 1 des mêmes statuts (p. 5) parle de l'établissement public « créé par le décret n° 2021-441 ».
- **statut_juridique** : article 1 du décret et article D. 711-2, 6° du code de l'éducation (LEGIARTI000054870622, en vigueur depuis le 20 septembre 2026), qui lui applique « le statut d'institut et d'école extérieurs aux universités ».
- **tutelle** : fiche de poste publiée par l'école en août 2021, après le décret (p. 1 du PDF) : « Placée sous la tutelle du ministre chargé de l'enseignement supérieur ». Le décret de 2021 n'emploie pas le mot « tutelle ».
- **nom_officiel** : l'annuaire de l'administration écrit « École nationale supérieure de chimie - Montpellier » ; le nom retenu est celui du décret.
- **siren, categorie_juridique** : unité active dans Sirene, catégorie 7383, « Établissement public national à caractère scientifique culturel et professionnel » (avis de situation, p. 1). Aucune date de début d'activité utilisable n'y figure. La page de l'Annuaire des entreprises, qui refuse l'accès automatique, n'a pas été ouverte : les valeurs ont été lues dans l'API Recherche d'entreprises et dans l'avis de situation.
- **perimetre** : le jeu de données « PLF 2027 - Liste d'opérateurs par programme et ministère » (data.economie.gouv.fr) contient le SIREN de l'établissement, sous le libellé « ECOLE NATIONALE SUPERIEURE DE CHIMIE DE MONTPELLIER », statut « EPSCP », catégorie « Ecoles et formations d'ingénieurs », programme 150, ministère « Enseignement supérieur, recherche et espace ». La catégorie a sa propre ligne dans la liste du projet (EFI). L'école ne figure pas sous un autre identifiant de la liste.
