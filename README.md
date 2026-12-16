# Réparti — Gestion des charges locatives

Application web autonome de gestion et de répartition des factures JIRAMA entre deux logements (RDC et 1er étage).

**Version source : 1.6.0**  
**Technologie :** HTML5, CSS3 et JavaScript natif.  
**Dépendances externes :** aucune.

## Fonctionnalités présentes dans cette version

- Tableau de bord des périodes, montants et consommations.
- Saisie des factures d'électricité et d'eau avec périodes de facturation distinctes.
- Répartition de l'électricité à partir du compteur général et des sous-compteurs.
- Gestion du cas où le relevé du sous-compteur du 1er étage est indisponible.
- Répartition de l'eau selon les effectifs et les événements de présence/absence.
- Historique des périodes et des paiements.
- Références de paiement séparées pour l'électricité et l'eau.
- Génération et téléchargement d'un décompte partageable (PNG), avec partage natif lorsque le navigateur le permet.
- Export et restauration des données au format JSON.
- Paramétrage des libellés des logements.
- Interface responsive pour ordinateur, tablette et mobile.

## Démarrage local

1. Télécharger ou cloner ce dépôt.
2. Ouvrir `index.html` dans un navigateur récent (Chrome ou Edge recommandé).
3. Aucune installation, compilation ou commande npm n'est nécessaire.

## Publication avec GitHub Pages

Le workflow `.github/workflows/deploy.yml` vérifie la présence du fichier `index.html`, puis publie automatiquement l'application sur GitHub Pages à chaque `push` sur `main`.

1. Dans le dépôt GitHub, ouvrir **Settings → Pages**.
2. Dans **Build and deployment**, choisir **GitHub Actions** comme source.
3. Enregistrer.
4. Effectuer un `push` sur `main` ou lancer manuellement le workflow depuis **Actions**.

Le déploiement n'exige ni compilation, ni dépendance npm, ni secret GitHub.

## Build Android API 29

Le workflow `.github/workflows/android-api29.yml` transforme la source HTML en application Android via Capacitor et génère un APK Debug installable avec `targetSdkVersion 29`.

- Déclenchement : push/PR vers `main`, ou lancement manuel dans **Actions**.
- Artefact : `Reparti-Android-API29-Debug`.
- L'APK est signé avec la clé de débogage Android générée par Gradle ; il convient aux tests et à l'installation directe, pas à une publication Play Store.
- Identifiant Android : `mg.appforge.reparti`.

## Stockage et sauvegardes

- Les données métier sont stockées dans le `localStorage` du navigateur et du profil utilisateur courant.
- Les données ne sont pas automatiquement partagées entre appareils ou navigateurs.
- Utiliser régulièrement l'export JSON depuis l'application et conserver les sauvegardes dans un emplacement sûr.
- La suppression des données locales ou le changement de profil/navigateur peut rendre l'historique inaccessible si aucune sauvegarde n'a été exportée.
- Le dépôt GitHub contient le code source, pas les données personnelles enregistrées dans le navigateur.

## Structure du dépôt

```text
Reparti/
├── .github/
│   └── workflows/
│       ├── deploy.yml          # Validation et déploiement GitHub Pages
│       └── android-api29.yml   # Build APK Android API 29
├── capacitor.config.json # Configuration Capacitor Android
├── package.json          # Dépendances du build Android
├── index.html            # Application complète (HTML + CSS + JavaScript)
├── README.md           # Présentation et instructions
├── CHANGELOG.md        # Historique des versions du dépôt
└── .gitignore          # Fichiers locaux à ne pas versionner
```

## Limites techniques connues

Cette version est une application locale mono-utilisateur : elle ne comporte ni backend, ni authentification serveur, ni synchronisation cloud ou multi-utilisateur. GitHub Pages héberge les fichiers statiques mais ne fournit pas ces services.

Le partage natif de fichiers et l'accès au sélecteur de dossiers dépendent des capacités et des permissions du navigateur. L'export JSON reste la solution de sauvegarde portable.

## Source

Le fichier `index.html` reprend la source Réparti v1.6.0 fournie pour ce projet. Les règles de calcul et les fonctionnalités métier n'ont pas été réécrites dans le cadre de la préparation du dépôt.
