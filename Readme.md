# Musubi 結び

**Le réseau social qui te relie.**

Réseau social mobile-first — profils, publications, messagerie et communautés.
Édité par **Void Studio**.

---

## ✨ Fonctionnalités

### Déjà là (v3 base)
- 👤 **Comptes** : inscription avec code de vérification (email ou téléphone), connexion, mot de passe oublié, OAuth Google
- 📝 **Feed** : publications texte, fil d'actualité en temps réel

### En route
- 📸 Photos, réactions, commentaires
- 👤 Profils, amis
- 💬 Messagerie instantanée
- 👥 Groupes, ⭐ Stories, 🔔 Notifications
- 🛡️ Modération automatique

---

## 🛠 Stack

| Couche | Techno |
|--------|--------|
| Backend | Python 3.11 · Flask 3 |
| Base | Turso (SQLite distribué) |
| Frontend | HTML / CSS / JS vanilla |
| Emails | Brevo API |
| Hébergement | Render (API) + Vercel (frontend) |

---

## 📁 Structure

```
musubi/
├── backend/     → API Flask (auth, posts, database, mailer, utils)
├── frontend/    → Pages statiques (index, feed) + css + js
├── requirements.txt
├── CONTEXT.md   → Mémoire du projet (à lire en premier)
└── README.md
```

---

## 🚀 Lancer en local

```bash
cd backend
pip install -r ../requirements.txt
python app.py
# → http://localhost:5000  (base sqlite locale si TURSO_URL absent)
```

## 🌐 Déploiement

1. **Render** : service web → build `pip install -r requirements.txt` → start `python backend/app.py` → ajouter les variables d'environnement (voir CONTEXT.md)
2. **Vercel** : déployer le dossier `frontend/` → dans `frontend/js/config.js`, mettre l'URL Render dans `API_URL`

---

<div align="center">

🏢 Édité par **Void Studio**

© 2026 Void Studio — Tous droits réservés.

</div>
