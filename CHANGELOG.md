# Historique des versions

## 1.6.2 — Intégration du client AppForge V3

- Intégration du SDK central AppForge V3 dans le HTML autonome.
- Ajout de l’activation de licence et de l’essai gratuit de 7 jours, sous contrôle du Worker.
- Vérification du statut, synchronisation automatique au démarrage et à la reconnexion.
- Snapshots D1 avec confirmation explicite pour la première restauration et les conflits ; aucune résolution silencieuse.
- Conservation des données locales en cas d’indisponibilité, d’expiration ou de révocation.
- Product ID client : `REPARTI` ; activation de production et politique D1 à confirmer.
- Stockage Android Keystore non encore intégré ; localStorage reste le repli.


## 1.6.1 — Audit technique et corrections

- Correction de la version inscrite dans les sauvegardes locales (1.6.1 au lieu de 1.5.0).
- Renforcement de la validation des fichiers JSON importés : taille, structure, identifiants uniques et montants non négatifs.
- Ajout des informations À propos & Support, de la signature AppForge Studio et des mentions de confidentialité.
- Documentation corrigée : livraison Android Release signé API 29, sans APK Debug.
- Intégration AppForge V3 et activation Cloud laissées explicitement non validées tant que le Product ID et la politique D1 de production ne sont pas confirmés.

## 1.6.0 — Source initiale du dépôt

- Intégration de la source HTML autonome fournie pour Réparti.
- Ajout de la documentation de démarrage, de publication GitHub Pages et de sauvegarde locale.
- Aucun changement volontaire apporté aux calculs métier de la source.
