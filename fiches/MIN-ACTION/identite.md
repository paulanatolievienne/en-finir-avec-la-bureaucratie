---
entite: MIN-ACTION
bloc: identite
nom_officiel: Ministère de l'Action et des Comptes publics
sigle:
siren: 130019763
categorie_juridique: 7113
statut_juridique: Administration centrale de l'État (ministère)
tutelle: aucun
texte_fondateur: Décret relatif aux attributions du ministre de l'action et des comptes publics (Journal officiel, JORFTEXT000052457210)
texte_fondateur_url:
annee_creation: introuvable
siege: Paris
site_officiel: https://www.economie.gouv.fr/
perimetre: inclus
perimetre_motif: Ministère du Gouvernement en fonctions, recensé comme « Administration centrale (ou Ministère) » par l'annuaire de l'administration (fiche modifiée le 15 décembre 2026) et unité active dans Sirene.
rattachement:
sources:
  - nom_officiel, siege, site_officiel, texte_fondateur, perimetre: https://lannuaire.service-public.gouv.fr/gouvernement/9f101ac7-9a0e-4d62-8b27-8109876dff94
  - statut_juridique: https://api-lannuaire.service-public.fr/api/explore/v2.1/catalog/datasets/api-lannuaire-administration/records?where=id%3D%229f101ac7-9a0e-4d62-8b27-8109876dff94%22&limit=1
  - siren, categorie_juridique: https://recherche-entreprises.api.gouv.fr/search?q=130019763
---

## Notes

- **siren, categorie_juridique** : l'API Recherche d'entreprises donne, pour le SIREN 130019763, « MINISTERE DE L'ACTION ET DES COMPTES PUBLICS », nature juridique 7113 (Ministère), unité active (`etat_administratif` = A), siège au 139 rue de Bercy, 75012 Paris. Un ministère n'a pas de personnalité morale propre : la personne morale est l'État. La page annuaire-entreprises.data.gouv.fr/entreprise/130019763 renvoie une protection anti-robot ; je ne l'ai pas contournée et j'ai cité l'API à la place.
- **statut_juridique** : l'annuaire de l'administration classe l'entité en `type_organisme` « Administration centrale (ou Ministère) » (enregistrement de données ouvertes cité dans les sources, même identifiant que la page de l'annuaire).
- **tutelle : aucun**. Un ministère n'est pas placé sous la tutelle d'un autre ministère. C'est une administration centrale de l'État dirigée par un membre du Gouvernement. L'annuaire ne lui donne aucune entité de rattachement et le présente comme la tête de ses propres services (DGFiP, DGDDI, direction du budget, DGAFP, DAE, DINUM, DITP, TRACFIN, AIFE, etc.).
- **texte_fondateur** : l'annuaire de l'administration cite, sous « Textes de loi et références », deux textes : « Attributions de la ministre de l'action et des comptes publics (décret) », lien https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000052457210, et « Composition du gouvernement (décret) », lien https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053525953. Légifrance a répondu 403 à mon accès automatique : je n'ai pas pu ouvrir ces textes, d'où `texte_fondateur_url` laissé vide. Des sites non officiels donnent pour ce décret d'attributions le numéro 2025-1020 du 29 octobre 2025. Je n'ai pas pu le vérifier sur une source officielle (Légifrance, info.gouv.fr et economie.gouv.fr refusent l'accès automatique), donc il ne figure pas dans le champ. Un relecteur pourra le confirmer sur Légifrance.
- **annee_creation : introuvable**. L'intitulé « ministère de l'action et des comptes publics » dépend des décrets de composition du Gouvernement et d'attributions, que je n'ai pas pu ouvrir (Légifrance en 403). Les dates trouvées ne sont pas des dates de création du ministère : 2 avril 2014 dans Sirene (date d'immatriculation de l'unité légale), 27 novembre 2017 dans l'annuaire (création de la fiche de l'annuaire). Je ne les reprends donc pas. Cherché aussi sur info.gouv.fr (captcha), economie.gouv.fr (403), senat.fr et assemblee-nationale.fr (aucune page trouvée).
- **site_officiel** : l'annuaire donne trois sites : https://www.economie.gouv.fr/ (le premier, retenu), https://www.transformation.gouv.fr et https://www.budget.gouv.fr.
- **siege** : Bâtiment Colbert, 139 rue de Bercy, 75012 Paris (annuaire), même adresse dans Sirene.
