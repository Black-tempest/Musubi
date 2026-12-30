# CONTEXT — Projet Musubi (v3)

Ce fichier sert de mémoire pour reprendre le projet à tout moment.
Si une nouvelle conversation commence, colle ce fichier en premier.

---
## ⚠️ RÈGLES D'OR POUR L'IA (À LIRE EN PREMIER)

1. **L'utilisateur (Raijin) est sur téléphone Android** et utilise GitHub mobile. Il n'est PAS développeur.
2. **TOUJOURS donner les fichiers COMPLETS** (pas de « cherche et remplace », pas de « modifie la ligne X »). S'il y a trop de lignes, découper en 2 ou 3 parties claires.
3. **Pas de React, pas de Node.js.** On garde le moteur Flask + JS Vanilla, plus léger et plus rapide.
4. **Anonymat total** : le nom de Raijin (ou Black-tempest) ne doit JAMAIS apparaître dans le code, le site ou le README. Le créateur officiel est **Void Studio**.
5. **Pas de panneau Admin manuel** : supprimé pour raisons de sécurité. On misera sur l'automatisation (filtres anti-spam, modération auto).
6. **Tutoiement, réponses courtes et directes.** Utiliser des emojis (🤜🤛, 🚀).
7. **Règle du HTML/CSS/JS** : Le HTML c'est l'afficheur, le CSS c'est le dessinateur. Toujours donner les deux si on change le design.
8. **AUCUNE clé / secret dans le repo.** Tout passe par les variables d'environnement (Render).

---

## 1. Vue d'ensemble

**Nom de l'app** : Musubi (結び — « le lien »)
**Studio** : Void Studio
**Type** : Réseau social moderne (mobile-first)
**Version** : v3 — nouvelle base propre, repartie de la v2 (Sukima) et rebrandée.
**Dépôt GitHub** : https://github.com/Black-tempest/Musubi

**Historique** :
- v1 = « Suki » / Nexa — grosse app Flask+SocketIO (abandonnée : trop d'imprévus)
- v2 = « Sukima » — refonte propre (auth OTP + feed minimal), abandonnée au profit de la v3
- v3 = « Musubi » — celle-ci 🚀

**Architecture** :
- Frontend statique → Vercel (ex. `musubi.vercel.app`)
- Backend Flask → Render (plan gratuit, Frankfurt)
- Base → Turso (SQLite distribué)
- Emails OTP → Brevo API
- OTP téléphone → Bot Telegram
- Login Google → OAuth (optionnel)
- Médias → imgbb (à réintégrer à l'étape 2)

**Design** :
- Feed actuel (repris de la v2) : style « petit journal » crème (`#f7f0e8`), police serif pour les titres.
- Page auth : thème sombre (`#080a10`) avec accents violet `#7c5cff` + cyan `#00d9ff`.
- ⚠️ À trancher : garder le feed crème ou repasser tout en sombre violet/cyan.

---

## 2. Stack Technique

- **Backend** : Python 3.11.11, Flask 3.0.3, Flask-Cors 4.0.1, requests 2.32.3
- **Base** : Turso via `libsql-experimental` 0.0.51 (fallback sqlite3 local si pas de TURSO_URL)
- **Frontend** : HTML5 + CSS3 + JavaScript Vanilla
- **Hébergement** : Render (backend) + Vercel (frontend statique)

---

## 3. Variables d'environnement Render

| KEY | DESCRIPTION |
|-----|-------------|
| PYTHON_VERSION | 3.11.11 |
| MUSUBI_SECRET | Clé secrète Flask (à générer, jamais dans le repo) |
| TURSO_URL | URL de la base Turso |
| TURSO_TOKEN | Token Turso |
| BREVO_API_KEY | Clé API Brevo (envoi des codes par email) |
| MAIL_EMAIL | Email expéditeur vérifié sur Brevo |
| TELEGRAM_BOT_NAME | Nom du bot Telegram (ex: MusubiBot) |
| TELEGRAM_BOT_TOKEN | Token du bot (BotFather) |
| GOOGLE_CLIENT_ID | (optionnel) Client ID Google OAuth |
| GOOGLE_CLIENT_SECRET | (optionnel) Client Secret Google OAuth |
| GOOGLE_REDIRECT_URI | (optionnel) sinon calculée automatiquement depuis la requête |
| FRONTEND_URL | URL du frontend (ex: https://musubi.vercel.app) pour la redirection après Google |

⚠️ Rappel : les clés de la v1 (Suki) ont fuité dans un repo public → **elles sont à considérer comme compromises, ne plus les réutiliser**.

---

## 4. Structure du projet (v3)

```
musubi/
├── backend/
│   ├── app.py            Point d'entrée Flask (CORS, health, Telegram webhook, delete account)
│   ├── auth.py           Login / register / OTP / forgot-reset / Google OAuth
│   ├── database.py       Connexion Turso + requêtes (users, sessions, verifs, posts)
│   ├── mailer.py         Envoi des codes par Brevo API
│   ├── posts.py          Feed : GET /api/posts, POST /api/posts
│   └── utils.py          Hash PBKDF2, tokens, validations, log
├── frontend/
│   ├── index.html        Connexion / Inscription (OTP, date de naissance, pays)
│   ├── feed.html         Fil d'actualité (« petit journal »)
│   ├── css/              base.css, auth.css, feed.css
│   └── js/               config.js, app.js, auth.js, feed.js
├── requirements.txt
├── CONTEXT.md            Ce fichier
└── README.md
```

---

## 5. Ce qui est FAIT (base v3 — testée en local le 31/12/2026)

✅ **Auth complète** :
- Inscription avec OTP 6 caractères (email → Brevo / téléphone → bot Telegram), codes valables 10 min
- Âge calculé depuis la date de naissance, blocage < 13 ans
- Login par username / email / téléphone
- Mot de passe oublié + reset par OTP
- OAuth Google (redirection vers le feed avec token dans localStorage)
- Suppression de compte (`DELETE /api/auth/delete`)
- Sessions 30 jours, mot de passe PBKDF2-SHA256 100 000 itérations

✅ **Feed minimal** :
- `GET /api/posts` → 30 derniers posts (auteur : username, display_name, avatar)
- `POST /api/posts` → texte seul, max 500 caractères, auth obligatoire

✅ **Frontend** : page auth (login/register/OTP/pays/date), feed avec wake-up loader Render

✅ **Tests locaux passés** : health, register, login, create post, feed, post sans auth → 401, delete account

---

## 6. Base de données Turso (tables actuelles)

- `users` : id, username, email, phone, phone_verified, age, password_hash, display_name, avatar, bio, verified, created_at
- `sessions` : token, user_id, created_at, expires_at
- `pending_verifications` : id, contact, code, expires_at
- `posts` : id, user_id, content, created_at

---

## 7. Conventions de code

**Python** :
- Log via `log("message")` de utils.py (préfixe [VOID])
- Réponses API : `{"ok": true, ...}` ou `{"ok": false, "error": "..."}`
- La base utilise `_run_with_retry()` (Turso ferme les connexions idle → reconnexion par opération)
- `execute_last_id()` gère `last_insert_rowid()` de Turso

**JavaScript** :
- Objet global : `Musubi` — `Musubi.token`, `Musubi.user`, `Musubi.loadAuth()`, `Musubi.saveAuth()`
- localStorage : `musubi_token`, `musubi_user`
- Toast : `showToast(message, type)` — success / error / info
- `config.js` : `API_URL` à remplir au déploiement (vide = même origine), intercepte fetch pour `/api/*` + wake-up loader

**CSS** :
- Variables dans :root (base.css)
- Mobile-first

---

## 8. PROCHAINE ÉTAPE — compléter le feed

1. **Photos dans les posts** : upload imgbb (variable IMGBB_KEY), champ `image` dans `posts`
2. **Réactions** : table `post_likes` (post_id, user_id, reaction), endpoints like/unlike
3. **Commentaires** : table `post_comments`, endpoint GET/POST par post
4. Brancher le frontend (feed.js) sur ces nouveaux endpoints

---

## 9. TO-DO LIST (roadmap v3)

1. ✅ Base + auth (fait)
2. 📝 Feed complet : photos, réactions, commentaires
3. 👤 Profils (avatar, bio, page profil)
4. 🤝 Amis / follows
5. 💬 Messagerie instantanée (WebSocket — Flask-SocketIO à ajouter)
6. 👥 Groupes (rôles, chat de groupe)
7. ⭐ Stories
8. 🔔 Notifications
9. 🛡️ Modération auto (mots interdits, anti-spam, signalements)
10. 🌍 Multilingue
11. 📄 Pages
12. 📱 APK via Capacitor

---

Dernière mise à jour : 31 décembre 2026 — Version 3.0 (base)
