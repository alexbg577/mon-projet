# Comut - Application de partage privée

## Structure du projet (3 projets en 1)

### 1. comut-backend (Node.js/Express + MongoDB)
**Repo:** https://github.com/alexbg577/comut-backend
**Hébergement:** Render.com
**URL:** https://comut-backend.onrender.com

Fonctionnalités:
- Auth (register/login/verify/forgot-password)
- Gestion des groupes (create/join/manage)
- Upload de fichiers (Cloudinary, max 3GB)
- Posts, Comments, Likes, Favorites
- Système d'owner (pelassyalexandre@gmail.com)

### 2. comut-app (React Native Expo)
**Repo:** https://github.com/alexbg577/comut-app
**Build APK:** Cloud (EAS Build)

4 onglets:
- Publications (filtres + tri)
- Shorts (style TikTok)
- Favoris
- Compte (groupes + password)

### 3. comut-web (GitHub Pages)
**URL:** https://alexbg577.github.io/comut-web/
**Repo:** https://github.com/alexbg577/comut-web

Site de présentation/tutoriel

## Variables d'environnement (Backend)

```
MONGODB_URI=mongodb+srv://pelassyalexandre_db_user:Dpdb9F26DKpUBeQ2@cluster0.tedndbu.mongodb.net/?appName=Cluster0
JWT_SECRET=changez_ce_secret_jwt_super_long_random
RESEND_API_KEY=re_BXJ8po6o_A9bPyyoDRr2dPenNRjeQrzja
CLOUDINARY_CLOUD_NAME=dc0pukumb
CLOUDINARY_API_KEY=275815242643133
CLOUDINARY_API_SECRET=275815242643133
COMUT_OWNER_EMAIL=pelassyalexandre@gmail.com
BASE_URL=https://comut-backend.onrender.com
```

## Comment builder l'APK

1. Aller sur https://github.com/alexbg577/comut-app
2. Suivre les instructions EAS Build ou lancer:
   ```bash
   cd comut-app
   npx eas build --platform android --profile preview
   ```
3. Le build se fait dans le cloud, vous recevrez un lien de téléchargement

## Déployer le backend sur Render

1. Aller sur https://render.com
2. Connecter le repo GitHub `alexbg577/comut-backend`
3. Ajouter les variables d'environnement
4. Deploy!

## Compte propriétaire (Comut Owner)

Email: pelassyalexandre@gmail.com
- Accès complet à tous les comptes (supprimer, modifier MDP)
- Accès complet à tous les groupes
- Gestion globale

## Notes techniques

- Offline-first (synchronisation auto quand connexion revient)
- Upload en arrière-plan
- Support jusqu'à 3GB par fichier
- Fichiers ZIP décompressés à la volée dans l'app
- Rotation auto pour les vidéos/photos en plein écran
