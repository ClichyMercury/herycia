<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/mark_dark.png" />
    <img src="assets/branding/mark.png" alt="Logo Herycia" height="96" />
  </picture>

  # Herycia

  **L'app mobile qui aide à composer ses tenues et explique pourquoi les couleurs vont ensemble.**

  ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
  ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
  ![Riverpod](https://img.shields.io/badge/Riverpod-1B4F8F?style=flat-square)
  ![Drift](https://img.shields.io/badge/Drift-003B57?style=flat-square&logo=sqlite&logoColor=white)
  ![iOS et Android](https://img.shields.io/badge/iOS_%7C_Android-222222?style=flat-square)
</div>

<p align="center">
  <img src="docs/captures/accueil.webp" alt="Accueil : deux façons de composer une tenue" width="24%" />
  <img src="docs/captures/resultats.webp" alt="Tenues proposées à partir d'une chemise bleu ciel" width="24%" />
  <img src="docs/captures/composer.webp" alt="Composition d'une tenue sur le mannequin" width="24%" />
  <img src="docs/captures/evaluation.webp" alt="Évaluation d'une tenue : score et suggestions" width="24%" />
</p>

## Ce que fait l'app

- **Partir d'une pièce** : on choisit un vêtement et sa couleur, l'app propose des tenues complètes.
- **Composer une tenue** : un mannequin s'habille en direct selon les pièces, les couleurs et la silhouette (droite, sablier ou ample).
- **Évaluer** : un score sur 100, les points forts et des changements à essayer d'un tap.
- **Guide des couleurs** : les principes d'harmonie et les associations conseillées, par famille.
- **Favoris et compositions** : enregistrés sur l'appareil, puis synchronisés avec le compte.

Le score reste indicatif : les goûts de la personne passent avant.

<p align="center">
  <img src="docs/captures/couleurs.webp" alt="Choix de la couleur d'une pièce" width="24%" />
  <img src="docs/captures/guide.webp" alt="Guide des couleurs" width="24%" />
</p>

## Lancer l'app

Il faut un SDK Flutter avec Dart 3.12.2 ou plus récent.

```sh
flutter pub get
flutter run --dart-define=USE_MOCK_API=true
```

Cette commande utilise le faux serveur intégré à l'app : aucun compte à créer, aucune connexion nécessaire. Pour essayer l'espace membre : `demo@herycia.app` / `motdepasse123`.

Son moteur de recommandation est volontairement simplifié. Les vrais scores sont calculés par le serveur.

Pour viser un autre serveur : `--dart-define=API_BASE_URL=http://localhost:8000/api/v1`.

## Choix techniques

- **Hors ligne d'abord** : favoris et compositions s'écrivent dans une base locale (Drift). Une file d'opérations les envoie au retour du réseau. Le catalogue est gardé en cache, et une ancienne réponse est toujours affichée avec sa date.
- **Session** : le jeton est gardé dans Keychain ou Keystore. Un seul composant gère son renouvellement, une demande à la fois.
- **Mannequin dessiné en code** : un `CustomPainter` trace les vêtements, sans image à télécharger.
- **Faux serveur** : il suit le même contrat que le vrai et sert de base aux tests de parcours.
- **Design system** : couleurs, typographie, espacements et composants sont centralisés, avec un thème clair et un thème sombre.

## Organisation du code

```
lib/
├── app/             Démarrage et navigation (go_router)
├── core/            Client d'API, base locale, configuration
├── design_system/   Thème, jetons de design et composants
├── features/        Une fonctionnalité par dossier : domain, data, application, presentation
├── l10n/            Textes de l'interface
└── mock_backend/    Faux serveur intégré
```

## Tests

```sh
flutter test
```

Plus de 200 tests : modèles, client d'API, base locale, composants et parcours complets.

## Auteur

Application mobile développée par **Gaël Sassan** : [gsdot.dev](https://gsdot.dev) · [GitHub](https://github.com/ClichyMercury)

L'API Laravel et le moteur de recommandation sont dans un projet séparé, développé par un autre membre de l'équipe.
