# Publier sur GitHub Pages

## Étape 1 — Copier le dossier dans un endroit "stable"

Le dossier actuel est dans le sandbox Cowork. Copie-le sur ton bureau ou dans `C:\Users\JeremyS\Documents\` :

```powershell
Copy-Item -Recurse "C:\Users\JeremyS\AppData\Roaming\Claude\local-agent-mode-sessions\8f32c6e9-558b-4488-843b-85d85f1cc88c\01c51e17-3561-4b9d-8e67-1522f5d20a9d\local_40830e51-6eb0-413d-8fd3-b6f85084374d\outputs\gr20-blog" "$env:USERPROFILE\Documents\gr20-blog"
cd "$env:USERPROFILE\Documents\gr20-blog"
Remove-Item -Recurse -Force .git -ErrorAction SilentlyContinue
```

## Étape 2 — Créer le repo GitHub

Deux options.

### Option A — Avec GitHub CLI (`gh`) si installé

```powershell
gh auth login            # une seule fois, suis les instructions
gh repo create gr20-2026 --public --source=. --remote=origin --description "Blog kitsch GR20 2026"
git init -b main
git add .
git commit -m "Initial commit"
git push -u origin main
```

### Option B — Via le site GitHub

1. Va sur https://github.com/new
2. Nom du repo : `gr20-2026` (ou ce que tu veux)
3. Visibilité : **Public** (obligatoire pour GitHub Pages gratuit)
4. **NE coche RIEN** (pas de README, pas de .gitignore — on les a déjà)
5. Clique "Create repository"
6. GitHub te montre les commandes. Dans ton terminal :

```powershell
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/TON_USERNAME/gr20-2026.git
git push -u origin main
```

À la première push, ton navigateur va s'ouvrir pour t'authentifier (ou utilise un Personal Access Token).

## Étape 3 — Activer GitHub Pages

1. Sur GitHub, va dans le repo → **Settings** → **Pages** (menu gauche)
2. Source : **Deploy from a branch**
3. Branch : **main** / **/ (root)**
4. Clique **Save**
5. Attends 1-2 minutes. URL finale :

```
https://TON_USERNAME.github.io/gr20-2026/
```

## Étape 4 — Vérifier

Ouvre l'URL dans un onglet privé pour ne pas être perturbé par le cache. Toutes les pages doivent fonctionner — fini le `ERR_FILE_NOT_FOUND`.

## Mises à jour ultérieures

Quand tu modifies un fichier (ajout d'une vraie playlist Spotify, photos après le retour, etc.) :

```powershell
cd "$env:USERPROFILE\Documents\gr20-blog"
git add .
git commit -m "Description du changement"
git push
```

GitHub Pages se met à jour automatiquement en 1-2 minutes.

## Domaine personnalisé (optionnel)

Si tu veux par exemple `gr20.parisbasketball.com` ou un domaine perso :
1. Achète/configure le domaine
2. Ajoute un fichier `CNAME` dans le repo contenant le domaine
3. Settings → Pages → Custom domain → entrer le domaine
4. Configurer les DNS chez ton registrar (CNAME vers `TON_USERNAME.github.io`)

---

Si quelque chose coince (auth refused, push rejeté, page 404 sur Pages), reviens vers moi avec le message d'erreur exact.
