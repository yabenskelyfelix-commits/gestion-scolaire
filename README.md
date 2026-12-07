# Collège Horizon — Application de gestion scolaire (LOG3550)

Application web full-stack de gestion scolaire développée dans le cadre du cours **LOG3550 — Conception et programmation de sites Web II** (DUT en TIC, ISTEAH — Automne 2026). Elle comprend une API REST **FastAPI** (SQLAlchemy 2.0, Pydantic v2, authentification JWT et hachage `bcrypt`) et un frontend **Next.js** (App Router et Tailwind CSS).

- **Dépôt GitHub :** https://github.com/yabenskelyfelix-commits/gestion-scolaire
- **Application déployée (démo en ligne) :** https://frontend-gestion-scolaire-production.up.railway.app

---

## Membres de l'équipe

- **Yabens-Kely Felix**
- **Jackensly Charles**
- **Aleus Morleus Dinia Bethsaïda**

---

## Fonctionnalités principales

- **Authentification administrateur (JWT) :** connexion via `POST /auth/login`, hachage des mots de passe avec `bcrypt`, protection de toutes les routes privées et déconnexion.
- **Tableau de bord (`/tableau-de-bord`) :** affichage du nombre total d'élèves, de classes et de matières (`GET /stats`).
- **Gestion des classes (`/classes`) :** ajout, affichage, modification et suppression d'une classe (`GET`, `POST`, `PUT`, `DELETE /classes`).
- **Gestion des élèves (`/eleves`) :** ajout, affichage, modification et suppression d'un élève, recherche par nom ou matricule (`q`), filtrage par classe (`classe_id`) et pagination (`skip`, `limit`).
- **Gestion des matières (`/matieres`) :** ajout, affichage, modification et suppression d'une matière et de son coefficient.
- **Saisie et gestion des notes (`/notes`) :** enregistrement, modification et suppression d'une note sur 100 pour un élève et une matière, avec filtrage par élève (`eleve_id`).
- **Relevé de notes (`/eleves/[id]`) :** affichage des notes par matière, calcul automatique de la moyenne générale pondérée par les coefficients (`GET /eleves/{id}/releve`) et mise en page optimisée pour l'impression.

---

## Architecture technique

| Couche | Technologies | Rôle |
| :--- | :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, SQLAlchemy 2.0, Pydantic v2 | Endpoints REST, validation des données, sécurité JWT/`bcrypt`, accès base de données (`port 8000`) |
| **Base de données** | SQLite (`sqlite:///./dev.db`) en local ; PostgreSQL en production | Persistance des tables `utilisateurs`, `classes`, `eleves`, `matieres` et `notes` |
| **Frontend** | Next.js (App Router), React, Tailwind CSS | Interface responsive et accessible, formulaires validés, appels API via `lib/api.js` (`port 3000`) |

---

## Prérequis système

- **Python** 3.11 ou supérieur et `pip`
- **Node.js** 20 ou supérieur et `npm`
- **Git**

---

## Installation et démarrage en local

### 1. Cloner le dépôt

```bash
git clone https://github.com/yabenskelyfelix-commits/devoir3-log3550.git
cd devoir3-log3550
```

### 2. Démarrer le backend (FastAPI — port 8000)

Dans un premier terminal :

```bash
cd backend
python -m venv .venv
```

Activez l'environnement virtuel :

- **Sous Windows (PowerShell) :**
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
- **Sous Linux / macOS / WSL :**
  ```bash
  source .venv/bin/activate
  ```

Installez les dépendances :

```bash
pip install -r requirements.txt
```

Créez le fichier `backend/.env` (à partir de `backend/.env.example`) avec le contenu suivant :

```env
DATABASE_URL=sqlite:///./dev.db
SECRET_KEY=cle-secrete-locale-a-remplacer-en-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
ADMIN_EMAIL=admin@collegehorizon.edu
ADMIN_PASSWORD=Admin123!
CORS_ORIGINS=http://localhost:3000
```

Lancez le serveur FastAPI (les tables et le compte administrateur de test sont créés automatiquement au démarrage) :

```bash
uvicorn app.main:app --reload --port 8000
```

- **API :** http://localhost:8000
- **Documentation interactive Swagger :** http://localhost:8000/docs

### 3. Démarrer le frontend (Next.js — port 3000)

Dans un second terminal, depuis la racine du dépôt :

```bash
cd frontend
npm install
```

Créez le fichier `frontend/.env.local` (à partir de `frontend/.env.example`) :

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Lancez le serveur de développement Next.js :

```bash
npm run dev
```

- **Application web :** http://localhost:3000
- **Page de connexion :** http://localhost:3000/connexion

---

## Identifiants de l'administrateur de test

- **Courriel :** `admin@collegehorizon.edu`
- **Mot de passe :** `Admin123!`

---

## Exécution des tests (Backend)

Dans le dossier `backend/` avec l'environnement virtuel activé :

```bash
pytest
```

---

## Structure du dépôt

```text
devoir3-log3550/
├── README.md
├── .gitignore
├── backend/
│   ├── .env.example
│   ├── requirements.txt
│   ├── tests/
│   └── app/
│       ├── main.py
│       ├── database.py
│       ├── models.py
│       ├── schemas.py
│       ├── auth.py
│       └── routers/
│           ├── __init__.py
│           ├── auth_router.py
│           ├── school_router.py
│           └── grades_router.py
└── frontend/
    ├── .env.example
    ├── package.json
    ├── CONTRAT_API.md
    └── app/
        ├── layout.js
        ├── globals.css
        ├── page.js
        ├── connexion/
        ├── components/
        ├── lib/
        └── (protege)/
            ├── layout.js
            ├── tableau-de-bord/
            ├── classes/
            ├── eleves/
            ├── matieres/
            └── notes/
```
