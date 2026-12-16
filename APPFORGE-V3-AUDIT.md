# Audit AppForge V3 — Réparti 1.6.2

Date : 16 décembre 2026  
Dépôt : `RMLala/Reparti`  
Branche de travail : `feature/android-api29-apk`  
Application Android : `mg.appforge.reparti`  
Product ID client : `REPARTI` (à vérifier dans D1 avant mise en service)

## Résumé

La source métier 1.6.0 a été conservée. La révision 1.6.2 a corrigé l'import et les informations de support ; la 1.6.2 intègre le client AppForge V3 dans le HTML autonome. La chaîne Android API 29 Release signé a réussi sur le commit `31730f1` (run GitHub Actions `49793966534`).

## Matrice de conformité

| Exigence | État | Constat |
| --- | --- | --- |
| HTML autonome | Testée | Source HTML autonome sans dépendance applicative externe. |
| Android API 29 Release signé | Testée | Build Gradle Release réussi ; signature vérifiée par apksigner. |
| APK Debug / API 23 | Hors périmètre | Aucun build Debug ni API 23 dans la livraison demandée. |
| Calculs et règles métier | Conservés | Pas de réécriture des règles de répartition dans cette correction. |
| Import JSON | Développée | Contrôle taille, structure, identifiants uniques et montants non négatifs ; restauration confirmée avant remplacement. |
| À propos & Support | Développée | Signature AppForge Studio, Made in Madagascar, version et contact support ajoutés. |
| Licence AppForge V3 | Intégrée côté client, non vérifiée en production | Écran d'activation/essai, contrôle de statut et Worker central intégrés ; éligibilité du Product ID à vérifier dans D1. |
| AppForge Cloud D1 | Intégrée côté client, recette en attente | SDK snapshots D1, renouvellement de jeton, reprise réseau et choix explicite initial/conflit intégrés ; tests Worker de production non exécutés. |
| Android Keystore | Non intégré | Le SDK utilise localStorage ; l'adaptateur natif `window.AppForgeNativeStorage` reste à développer. |
| R2 | Non requis actuellement | L'application ne synchronise que des données structurées ; aucun fichier binaire métier ne justifie R2. |
| Collaboration Workspace | Désactivée | Réparti est un outil mono-gestionnaire ; les deux logements ne sont pas des comptes utilisateurs. |
| PIN / biométrie | Non développé | Aucun verrouillage local dédié dans la source actuelle. |
| Thèmes clair/sombre et Lucide | Non conformes | La source actuelle utilise son thème clair et des symboles/emoji ; pas de thème sombre ni de bibliothèque Lucide intégrée. |
| CI et preuves | Partiellement testées | La compilation API 29 du commit `31730f1` est verte ; les corrections 1.6.2 nécessitent un nouveau run. |
| Production Worker / D1 | Non vérifiée | Aucun accès administrateur Worker/D1 n'a été utilisé pendant cet audit. |

## Décisions d'architecture

- Garder l'application Offline-First et mono-utilisateur.
- Ne pas activer le Workspace multi-utilisateur par défaut.
- Ne pas ajouter R2 tant qu'aucun fichier binaire métier ne le justifie.
- Utiliser le Worker central V3 : `https://appforge-license-api.lalainaadclick.workers.dev`.
- Prévoir l'essai de 168 heures côté serveur ; l'horloge locale ne doit pas faire autorité.
- Ne jamais inclure de secret administrateur, de clé privée ou de secret de signature dans le HTML ou l'APK.

## Blocages avant intégration V3 complète

1. Confirmer/contrôler le Product ID `REPARTI` dans la table produits D1 et son état actif.
2. Vérifier la politique Cloud du produit côté Worker ; ne pas supposer qu'elle est activée.
3. Intégrer le client V3 et son adaptateur de stockage Android sécurisé.
4. Relier les snapshots D1 aux données Réparti avec fusion des périodes distinctes et résolution explicite des conflits ; aucune copie ne doit être écrasée silencieusement.
5. Tester activation, essai 168 h, expiration, révocation, Cloud hors ligne/reprise et conflit avec le Worker de production.
6. Tester l'APK sur appareil Android API 29 ; la compilation CI seule ne prouve pas le lancement fonctionnel.

**Conclusion :** la livraison HTML + APK Release API 29 est techniquement construite sur le commit de référence. La version 1.6.2 apporte des corrections locales. Le client licence/Cloud V3 est désormais intégré à la source HTML. La conformité V3 complète n'est pas certifiée : politique D1, tests de production, stockage Android Keystore et validation APK restent à réaliser.
