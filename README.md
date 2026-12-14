# 3D Flyer

Aperçu 3D d'une carte A4 imprimée recto-verso puis pliée en deux. Tout tient dans `index.html` (sans build).

## Partage (Firebase)

Les fichiers partagés sont stockés dans Firebase Storage sous `previews/{id}/` (`ext.pdf`, `int.pdf`, `meta.json`), et le lien a la forme `https://<site>/?p={id}`.

Mise en place, une seule fois :

1. Console Firebase → **Storage** → activer le service (il faut le forfait Blaze, qui inclut un quota gratuit).
2. Déployer les règles et le site :
   ```sh
   npm i -g firebase-tools
   firebase login
   firebase deploy --only storage,hosting
   ```
3. Autoriser les téléchargements depuis le navigateur (CORS) :
   ```sh
   gcloud storage buckets update gs://dflyer-70e35.firebasestorage.app --cors-file=cors.json
   ```
4. Recommandé : Google Cloud Console → Identifiants → limiter la clé API aux domaines `dflyer-70e35.web.app` et `dflyer-70e35.firebaseapp.com`.

Le site est ensuite en ligne sur `https://dflyer-70e35.web.app`.
