# Configuration Git Submodules

## Repos GitHub

- **Principal** : `training_GYB`
- **Frontend** : `training_GYB_next`
- **Backend** : `training_GYB_django`

## Finaliser les submodules (repo principal)

Les repos frontend et backend sont déjà publiés. Reste à configurer le repo principal :

```bash
cd /path/to/training_GYB

# Supprimer les dossiers actuels (ils seront remplacés par les submodules)
rm -rf frontend backend

# Ajouter les submodules
git submodule add git@github.com:USERNAME/training_GYB_next.git frontend
git submodule add git@github.com:USERNAME/training_GYB_django.git backend

# Commit
git add .
git commit -m "Add frontend and backend as submodules"

# Ajouter le remote et push
git remote add origin git@github.com:USERNAME/training_GYB.git
git push -u origin main
```

## Cloner le projet complet

```bash
git clone --recurse-submodules git@github.com:USERNAME/training_GYB.git
```

## Workflow avec submodules

### Mettre à jour un submodule

```bash
cd frontend  # ou backend
git pull origin main
cd ..
git add frontend
git commit -m "Update frontend submodule"
```

### Mettre à jour tous les submodules

```bash
git submodule update --remote --merge
```
