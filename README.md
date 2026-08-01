# Gabriel Edits — Portfolio

Portfolio statique (HTML/CSS/JS pur, aucune dépendance à installer).

## Mettre en ligne avec GitHub Pages

1. Crée un nouveau dépôt sur GitHub, par exemple `gabriel-edits-portfolio`.
2. Ajoute ces 4 fichiers (`index.html`, `style.css`, `script.js`, ce `README.md`) à la racine du dépôt — via l'interface web GitHub ("Add file → Upload files") ou en ligne de commande :
   ```
   git init
   git add .
   git commit -m "Portfolio Gabriel Edits"
   git branch -M main
   git remote add origin https://github.com/TON-PSEUDO/gabriel-edits-portfolio.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings → Pages**.
4. Sous "Build and deployment" → **Source : Deploy from a branch**.
5. Choisis la branche **main** et le dossier **/ (root)**, puis **Save**.
6. Après 1-2 minutes, le site est en ligne à l'adresse :
   `https://TON-PSEUDO.github.io/gabriel-edits-portfolio/`

## Avant de publier — à personnaliser

- **Section "Réalisations"** (`index.html`, ligne avec `reel__placeholder`) : remplace chaque bloc par ton iframe Streamable ou une balise `<video>`, par exemple :
  ```html
  <iframe src="https://streamable.com/e/XXXXX" frameborder="0" allowfullscreen></iframe>
  ```
- **Titres/descriptions des projets** : remplace "Nom du projet" par tes vrais montages.
- **Contact** : remplace `contact@example.com` par ton vrai email, et le lien ComeUp par ton lien exact.
- **Logo/nom** : déjà réglé sur "Gabriel Edits".

## Nom de domaine personnalisé (optionnel)

GitHub Pages permet d'attacher un domaine perso (ex. `gabrieledits.com`) dans Settings → Pages → Custom domain, sans passer par Netlify.
