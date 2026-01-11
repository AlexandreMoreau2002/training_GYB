# Contexte Projet - Summit Blog

## Objectif

Projet d'apprentissage pour monter en compétence sur :
- **Django REST Framework** (API)
- **Next.js** (Frontend)

Deadline : Lundi (être à l'aise avec les deux frameworks, surtout front)

## Thème : Blog Escalade "Summit"

### Scope MVP

| Feature | Détails | Status |
|---------|---------|--------|
| **Articles** | CRUD, slug, catégories, tags, image URL externe | MVP |
| **Catégories** | bloc, voie, grande voie, alpinisme | MVP |
| **Tags** | M2M sur articles | MVP |
| **Auteurs** | User avec profil étendu | MVP |
| **Commentaires** | Nested (réponses) | MVP |
| **Auth** | Login/Logout JWT (pas de register) | MVP |
| **Seeds** | Admin + users + articles + commentaires | MVP |
| **Spots** | Falaises avec localisation | Later |
| **Likes** | Favoris articles | Later |
| **Upload images** | ImageField | Later |

## Direction Artistique

### Palette de couleurs

| Usage | Couleur | Tailwind |
|-------|---------|----------|
| Fond | `#FAFAF9` | stone-50 |
| Texte principal | `#1C1917` | stone-900 |
| Accent | `#EA580C` | orange-600 |
| Texte secondaire | `#78716C` | stone-500 |

### Style visuel

- Typographie forte (titres bold, corps lisible)
- Grands visuels pleine largeur
- Beaucoup d'espace blanc
- Cards avec ombres subtiles
- Micro-interactions sobres

## Stack Technique

### Backend (Django DRF)

- Django 6.0 + Django REST Framework
- SQLite (dev) → PostgreSQL (prod)
- JWT Authentication
- Python 3.12

### Frontend (Next.js)

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4

## Concepts à couvrir

### Django DRF

- [ ] ViewSets & Routers
- [ ] Serializers (nested, custom fields)
- [ ] Relations (ForeignKey, ManyToMany)
- [ ] Filtres, pagination, recherche
- [ ] Auth JWT
- [ ] Permissions custom
- [ ] Signals
- [ ] Management commands (seeds)

### Next.js

- [ ] App Router (layouts, pages, loading, error states)
- [ ] Server Components vs Client Components
- [ ] Data fetching patterns
- [ ] Dynamic routes `[slug]`
- [ ] Parallel routes / Intercepting routes
- [ ] Image optimization (next/image)
- [ ] Metadata API
- [ ] Server Actions

## Structure Git

- **Principal** : `training_GYB`
- **Frontend** : `training_GYB_next` → `frontend/`
- **Backend** : `training_GYB_django` → `backend/`

---

## État d'avancement API

### Fait
- [x] Dépendances installées (DRF, JWT, CORS, django-filter, Faker)
- [x] Structure apps Django créée (`apps/users`, `apps/articles`)
- [x] Settings configuré (DRF, JWT, CORS)
- [x] Modèles créés et migrés :
  - `Profile` (OneToOne User)
  - `Category`, `Tag`
  - `Article` (FK author, FK category, M2M tags)
  - `Comment` (nested avec self FK parent)
- [x] Signals pour création auto Profile
- [x] Admin configuré
- [x] Serializers créés :
  - `UserSerializer`, `UserMinimalSerializer`, `MeSerializer`
  - `CategorySerializer`, `TagSerializer`
  - `ArticleListSerializer`, `ArticleDetailSerializer`, `ArticleCreateUpdateSerializer`
  - `CommentSerializer`, `CommentCreateSerializer`
- [x] ViewSets et Views :
  - `CategoryViewSet` (ReadOnly, lookup by slug)
  - `TagViewSet` (ReadOnly, lookup by slug)
  - `ArticleViewSet` (CRUD, filtres, recherche, pagination)
  - `CommentViewSet` (nested sous articles)
  - `MeView` (GET/PUT/PATCH user authentifié)
- [x] URLs configurées :
  - `/api/auth/login/` - JWT login
  - `/api/auth/refresh/` - JWT refresh
  - `/api/me/` - User profile
  - `/api/articles/` - Articles CRUD
  - `/api/articles/<slug>/comments/` - Comments nested
  - `/api/categories/` - Categories list
  - `/api/tags/` - Tags list
- [x] Management command `seed` :
  - 4 catégories (Bloc, Voie, Grande Voie, Alpinisme)
  - 15 tags
  - 1 admin (admin/admin123) + 5 users
  - 15 articles
  - ~70 commentaires (avec replies)

### À faire
- [ ] Tests basiques (optionnel)

## État d'avancement Frontend

### Fait
- [x] Structure Next.js 16 App Router avec i18n (FR/EN)
- [x] Design system (Button, Input, composants UI)
- [x] Pages implémentées :
  - Page d'accueil (hero, articles featured, catégories)
  - Liste articles avec filtres et recherche
  - Détail article avec tags et catégorie
  - Création d'article (formulaire complet)
  - Édition d'article (formulaire réutilisable)
  - Liste des catégories
  - Détail catégorie avec articles associés
  - Login/Logout
  - Profil utilisateur
  - Admin users (staff only)
- [x] Système de commentaires complet :
  - Fetch et affichage des commentaires
  - Création de commentaires
  - Réponses nested
  - Rafraîchissement après création
- [x] Services API complets (articles, comments, categories, tags, auth, users)
- [x] State management avec Zustand (auth store)
- [x] Traductions FR/EN complètes

### À faire (optionnel)
- [ ] Pagination sur la liste d'articles
- [ ] Suppression d'article
- [ ] Mode sombre

## Endpoints API

| Méthode | URL | Description | Auth |
|---------|-----|-------------|------|
| POST | `/api/auth/login/` | Login JWT | Non |
| POST | `/api/auth/refresh/` | Refresh token | Non |
| GET/PUT/PATCH | `/api/me/` | Profil utilisateur | Oui |
| GET | `/api/articles/` | Liste articles | Non |
| POST | `/api/articles/` | Créer article | Oui |
| GET | `/api/articles/<slug>/` | Détail article | Non |
| PUT/PATCH | `/api/articles/<slug>/` | Modifier article | Oui (auteur) |
| DELETE | `/api/articles/<slug>/` | Supprimer article | Oui (auteur) |
| GET/POST | `/api/articles/<slug>/comments/` | Commentaires | GET: Non, POST: Oui |
| GET | `/api/categories/` | Liste catégories | Non |
| GET | `/api/tags/` | Liste tags | Non |
