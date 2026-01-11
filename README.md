# Summit - Blog Escalade

Projet d'apprentissage full-stack : **Django REST Framework** (API) + **Next.js** (Frontend).

## Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS v4 |
| Backend | Django 6.0, Django REST Framework, SQLite |
| Auth | JWT |

## Structure

```
training_GYB/
├── frontend/          # Next.js app (submodule)
├── backend/           # Django API (submodule)
├── .claude/           # Project context & decisions
└── README.md
```

## Quick Start

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed  # Load sample data
python manage.py runserver
```

API disponible sur `http://localhost:8000/api/`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

App disponible sur `http://localhost:3000`

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `/api/articles/` | Articles de blog |
| `/api/spots/` | Spots d'escalade |
| `/api/categories/` | Catégories |
| `/api/authors/` | Auteurs |
| `/api/comments/` | Commentaires |

## Design

Palette minimaliste inspirée de la roche :

- **Fond** : `#FAFAF9` (stone-50)
- **Texte** : `#1C1917` (stone-900)
- **Accent** : `#EA580C` (orange-600)

## Git Submodules

Ce repo utilise des submodules. Pour cloner avec les submodules :

```bash
git clone --recurse-submodules <url>
```

Ou après un clone classique :

```bash
git submodule update --init --recursive
```
