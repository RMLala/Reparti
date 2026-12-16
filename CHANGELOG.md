# Historique des versions

## 1.6.4 — Correction de l’enregistrement des périodes

- Correction du bouton Enregistrer : suppression des anciennes références aux champs `rdcAdjust` et `upAdjust` absents du formulaire.
- Contrôle préalable des champs nécessaires et message explicite en cas de formulaire incomplet.
- Ajout d’un contrôle CI de cohérence entre les champs lus par la sauvegarde et les identifiants HTML.
- Conservation des calculs de présence temporaire et des répartitions eau/électricité.


## 1.6.3 — Icône applicative et contrôle qualité

- Ajout d’une icône Réparti intégrée au HTML autonome (favicon et identité visuelle).
- Ajout de l’icône de lancement Android : adaptive icon à partir d’Android 8 et VectorDrawable de repli pour les versions antérieures.
- Ajout de contrôles CI sur la cohérence navigation/sections, les actions HTML, les fonctions essentielles et la configuration AppForge V3.
- Conservation des calculs métier, des données locales et du client AppForge V3 de la version 1.6.2.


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
