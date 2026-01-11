# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Summit** - Blog escalade pour apprentissage Django REST Framework + Next.js.

Voir `.claude/project-context.md` pour les décisions de design et le contexte complet.

## Development Commands

### Frontend (Next.js)

```bash
cd frontend
npm run dev      # Start development server (port 3000)
npm run build    # Production build
npm run lint     # Run ESLint
```

### Backend (Django)

```bash
cd backend
source .venv/bin/activate    # Activate Python virtual environment
python manage.py runserver   # Start development server (port 8000)
python manage.py migrate     # Apply database migrations
python manage.py makemigrations  # Create new migrations
python manage.py seed        # Populate database with test data (à créer)
```

## Architecture

### Structure Git

- Repository principal avec deux submodules : `frontend/` et `backend/`

### Frontend (`frontend/`)

- **Framework** : Next.js 16 (App Router), React 19, TypeScript
- **Styling** : Tailwind CSS v4
- **Structure** : `app/` directory (App Router)
- **Path alias** : `@/*` → root

### Backend (`backend/`)

- **Framework** : Django 6.0 + Django REST Framework
- **Database** : SQLite (dev)
- **Python** : 3.12
- **Structure** : `src/` (projet Django), apps dans `apps/`

## Design System

| Couleur | Hex | Tailwind |
|---------|-----|----------|
| Fond | #FAFAF9 | stone-50 |
| Texte | #1C1917 | stone-900 |
| Accent | #EA580C | orange-600 |
| Secondaire | #78716C | stone-500 |
