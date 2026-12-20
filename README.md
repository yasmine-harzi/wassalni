# 📦 Wassalni — Plateforme de suivi et de gestion des livraisons

Application web full-stack qui met en relation **vendeurs**, **clients** et **coursiers** pour gérer l'envoi et le suivi de colis, avec un espace **administrateur**.

> Projet d'équipe réalisé en 2026 dans le cadre de la Licence en Sciences Informatiques (ISTIC, Tunis), en méthode Agile.

## ✨ Fonctionnalités

- **4 rôles** avec chacun son tableau de bord : administrateur, vendeur, client, coursier (livreur)
- Inscription et connexion par rôle
- **Vendeur** : création de colis, liste de ses colis et de ses clients
- **Coursier** : colis disponibles, acceptation d'une livraison, mise à jour du statut, de la disponibilité et de la position
- **Client** : suivi de ses colis et historique des étapes de livraison
- **Notifications** (lecture individuelle ou globale)
- Gestion des **zones** de livraison et des profils

## 🛠️ Stack technique

| Couche | Technologies |
|---|---|
| Frontend | Angular 20, TypeScript, HTML/CSS |
| Backend | Python, FastAPI (API REST) |
| Base de données | MySQL |
| Outils | Git / GitHub (travail en branches), Postman |

## 🗂️ Structure

```
wassali-frontend/        Application Angular (pages, dashboards par rôle, services HTTP)
wassali-backend/main.py  API REST FastAPI
BaseDonne-Wassali.sql    Schéma MySQL : users, client, vendeur, coursier, colis, suivi_colis, notifications
```

## 🔌 Aperçu de l'API

| Méthode | Route | Rôle |
|---|---|---|
| POST | `/api/register-client`, `/api/register-vendeur`, `/api/register-livreur` | Inscription |
| POST | `/api/login` | Connexion |
| POST | `/api/colis/ajouter` | Création d'un colis (vendeur) |
| GET | `/api/colis/disponibles` | Colis à prendre en charge (coursier) |
| PATCH | `/api/colis/{id}/accepter`, `/api/colis/{id}/statut` | Prise en charge et statut |
| GET / POST | `/api/colis/{id}/suivi` | Historique de suivi |
| GET / PATCH | `/api/notifications/...` | Notifications |

## 🚀 Lancer le projet en local

**1. Base de données**

```bash
mysql -u root -p < BaseDonne-Wassali.sql
```

**2. Backend** (port 8000)

```bash
cd wassali-backend
pip install fastapi uvicorn mysql-connector-python
uvicorn main:app --reload
```

**3. Frontend** (port 4200)

```bash
cd wassali-frontend
npm install
npm start
```

## 🧭 Pistes d'amélioration

- Hachage des mots de passe (bcrypt) et authentification par jeton JWT
- Variables d'environnement pour la configuration de la base de données
- Tests automatisés côté API

## 👥 Équipe

Projet réalisé en équipe : Yasmine Harzi, Yosra Boughattas, Moatez Daknou, Amir Yahya.
