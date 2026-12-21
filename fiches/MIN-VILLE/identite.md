---
entite: MIN-VILLE
bloc: identite
nom_officiel: Ministère de la Ville et du Logement
sigle:
siren: 130026651
categorie_juridique: 7113
statut_juridique: Ministère (administration centrale de l'État)
tutelle: aucun
texte_fondateur: Décret n° 2025-1025 du 29 octobre 2025 relatif aux attributions du ministre de la ville et du logement
texte_fondateur_url: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457568
annee_creation: introuvable
siege: Paris
site_officiel: https://www.cohesion-territoires.gouv.fr/le-ministere
perimetre: inclus
perimetre_motif: Ministère du Gouvernement, classé « Administration centrale (ou Ministère) » par l'annuaire de l'administration et unité légale active dans Sirene (nature juridique 7113, Ministère).
rattachement:
sources:
  - nom_officiel, siege, site_officiel, texte_fondateur, perimetre, statut_juridique: https://lannuaire.service-public.gouv.fr/gouvernement/051be6c4-2693-45e0-9644-b84049e57f02
  - statut_juridique, perimetre: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%22051be6c4-2693-45e0-9644-b84049e57f02%22&limit=1
  - siren, categorie_juridique, statut_juridique: https://annuaire-entreprises.data.gouv.fr/entreprise/130026651
  - siren, categorie_juridique, statut_juridique: https://recherche-entreprises.api.gouv.fr/search?q=130026651
---

## Notes

- **siren, categorie_juridique** : l'API Recherche d'entreprises donne, pour le SIREN 130026651, « MINISTERE DE LA VILLE ET DU LOGEMENT », nature juridique 7113 (Ministère), unité active (`etat_administratif` = A), siège au 244 boulevard Saint-Germain, 75007 Paris, soit la même adresse que l'annuaire. Un ministère n'a pas de personnalité morale propre : la personne morale est l'État. D'autres unités Sirene aux noms proches sont cessées (`etat_administratif` = C) et ne sont pas reprises : 110067030 « Ministère du logement », 130016595 « Ministère du logement et de l'habitat durable », 110005006 « Ministère de la ville ».
- **statut_juridique** : l'annuaire de l'administration classe l'entité en `type_organisme` « Administration centrale (ou Ministère) » (enregistrement de données ouvertes cité dans les sources, même identifiant que la page de l'annuaire) ; Sirene lui donne la nature juridique 7113 « Ministère ».
- **tutelle : aucun**. Un ministère n'est pas placé sous la tutelle d'un autre ministère : c'est une administration centrale de l'État dirigée par un membre du Gouvernement. L'annuaire ne lui donne aucune entité de rattachement et le présente comme la tête de ses propres services (cabinet du ministre, délégation interministérielle à l'hébergement et à l'accès au logement, services sous autorité conjointe avec d'autres ministères).
- **texte_fondateur** : un ministère n'a pas d'acte de création au sens d'un établissement. Le texte retenu est celui que cite l'annuaire de l'administration sous « Textes de loi et références » : « Attributions du ministre de la ville et du logement (décret) », avec le lien https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457568, repris tel quel dans `texte_fondateur_url`. Légifrance refuse l'accès automatique (403). Texte lu dans les données ouvertes de la DILA : archive `Freemium_jorf_global_20261108-140000.tar.gz` (https://echanges.dila.gouv.fr/OPENDATA/JORF/), fichier `texte/version/JORF/TEXT/00/00/52/45/75/JORFTEXT000052457568.xml`. Identifiant JORFTEXT000052457568, intitulé « Décret n° 2025-1025 du 29 octobre 2025 relatif aux attributions du ministre de la ville et du logement », nature DECRET, numéro 2025-1025, NOR VLOX2529230D, daté du 29 octobre 2025, publié au JORF n° 0256 du 30 octobre 2025 (texte n° 72). Son article 1er (JORFARTI000052457575) fixe le champ du ministre : logement, construction, urbanisme, aménagement foncier, hébergement d'urgence et politique de la ville. Son article 3 (JORFARTI000052457577) lui donne autorité sur la délégation interministérielle à l'hébergement et à l'accès au logement et, conjointement avec d'autres ministres, sur la direction générale des collectivités locales (pour la politique de la ville), la direction générale de l'aménagement, du logement et de la nature et le commissariat général au développement durable. Il dispose en outre du secrétariat général prévu par le décret n° 2008-680 du 9 juillet 2008, que le décret vise. Les textes postérieurs qui citent ce décret dans les mêmes données (arrêté du 29 janvier 2026, deux arrêtés du 2 juin 2026, décret du 12 juin 2026 portant nomination au conseil d'administration du CSTB, décisions de délégation) ne le remplacent pas. L'annuaire, modifié le 29 octobre 2026, le cite toujours.
- **annee_creation : introuvable**. Le décret n° 2025-1025 fixe les attributions du ministre en fonctions et ne dit pas quand le ministère a été créé : 2025 n'est pas une année de création. Les autres dates trouvées ne sont pas non plus des dates de création du ministère : 6 juillet 2020 dans Sirene (date de création de l'unité légale, c'est-à-dire d'immatriculation) et 25 décembre 2024 dans l'annuaire (création de la fiche de l'annuaire). Je ne les reprends pas.
- **siege** : 244 boulevard Saint-Germain, 75007 Paris (annuaire) ; même adresse dans Sirene.
- **site_officiel** : seul site donné par l'annuaire. Le site lui-même renvoie une erreur 503 à un accès automatique (non contournée) : il n'a pas été consulté.
- **sigle** : laissé vide, faute de sigle officiel dans l'annuaire ou dans le décret.
