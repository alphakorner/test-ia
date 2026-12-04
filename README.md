# Osiris — interface Open-claude

`@ By Brice Jct · Alpha OS · Groupe Alpha Nex Strasbourg`

Osiris avec **l'interface d'Open-claude, à l'identique** (même code, même style, mêmes animations) et **toutes les fonctions d'Osiris** branchées derrière, avec la même logique qu'avant. Les clés restent dans ton Worker Cloudflare.

## 📦 Les 8 fichiers (tous à la racine, aucun dossier)

```
index.html               ← page d'entrée
app.js                   ← l'application complète (interface Open-claude + moteur Osiris, compilée)
style.css                ← le design Open-claude (clair + sombre)
config.js                ← adresse de ton Worker (aucune clé)
nvidia-proxy-worker.js   ← code du Worker Cloudflare (inchangé)
supabase-setup.sql       ← script Supabase (inchangé)
README.md                ← ce fichier
LICENSE                  ← licence MIT d'Open-claude (obligatoire, à garder)
```

## 🚀 Mise en ligne (GitHub Pages)

1. Dépose les 8 fichiers à la racine du dépôt (remplace les anciens).
2. Supprime les anciens fichiers qui ne servent plus (`osiris-bg.js`, `city.hdr`…).
3. GitHub → Settings → Pages → branche `main`, dossier `/ (root)`.
4. **Le Worker et Supabase ne changent pas : rien à refaire.** Même site, mêmes clés de stockage : les comptes, la mémoire et les conversations existants sont retrouvés.

## ✅ Ce qui est branché

| Fonction | Où |
|---|---|
| Comptes : connexion, inscription, code de secours, mot de passe oublié, déconnexion | Écran d'accueil · Paramètres › Compte |
| Conversations et réglages synchronisés sur tous les appareils | Automatique (`/threads`, `/settings`) |
| Mémoire synchronisée + mémoire automatique (`<memoire>`) | Paramètres › Mémoire |
| Profil, langue, longueur, ton, persona, créativité, instructions | Paramètres › Personnalisation |
| Skills perso (`#nom` dans le message) | Paramètres › Skills |
| Connecteurs MCP du client (compte, jetons chiffrés) + serveurs du navigateur | Paramètres › Connecteurs MCP |
| Photo (NVIDIA FLUX, secours gratuit) et vidéo (Kie.ai / Kling) | Menu Outils du chat, ou « fais-moi une photo de… » |
| Dictée, lecture à voix haute, appel vocal | Micro du chat · bouton haut-parleur · Outils › Appel vocal |
| Consommation (7 / 14 / 30 jours) | Paramètres › Consommation |
| Modèles NVIDIA et tous les fournisseurs branchés | Menu des modèles |

## 🛡️ Administration

Bouton **« @ By Brice Jct »** toujours en bas de page, même avant la connexion. Le **code admin est demandé à chaque ouverture**. Il n'est jamais écrit dans le site : c'est le Worker qui le vérifie.

Pages : Tableau de bord · Utilisateurs (fiche, conversations, déconnexion, suppression) · Configuration IA (modèle par défaut, température, longueur, langue, ton, persona, consignes pour tous, imposer, recherche web) · Skills pour tous · API & modèles (connexion directe à NVIDIA et aux autres fournisseurs, tester, lister) · Photo & vidéo · MCPs & Skills globaux · Outils avancés (clé NVIDIA partagée, diagnostic).

## ⚖️ Licence

Interface : Open-claude © 2025 Damien Chakma, licence MIT (voir `LICENSE`), modifiée pour Osiris. Non affiliée à Anthropic.
