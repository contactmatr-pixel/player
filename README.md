# Player

Lecteur audio web connecté à **Google Drive**, hébergé sur **Firebase Hosting** avec synchronisation des préférences (titres likés, pochettes personnalisées et durées) dans **Cloud Firestore**.

## Fonctionnalités
- Lecture en streaming optimisée depuis le dossier `PLAYER APP` de Google Drive
- Synchronisation Cloud Firestore par compte Google Drive (favoris, pochettes, durées) avec cache local `localStorage`
- Interface mobile-first avec mini-lecteur, plein écran, file d'attente et contrôles écran verrouillé (Media Session API)

## Déploiement Firebase
```bash
npx -y firebase-tools@latest deploy --only hosting,firestore
```
