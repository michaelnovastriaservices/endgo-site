# endgo.co

Site vitrine statique d'endgo : accueil, **endgo structure** (bâtiment, bardage, couverture, pose de panneaux) et **l'atelier endgo** (métallerie sur mesure, serrurerie).

HTML et CSS uniquement, sans étape de compilation ni appel à un service tiers. Police Outfit hébergée localement (licence SIL OFL, voir `assets/fonts/OFL.txt`).

## Structure

```
index.html        Accueil
structure.html    endgo structure
atelier.html      l'atelier endgo
cgv.html          Mentions légales et CGV
404.html          Redirige vers l'accueil
robots.txt        Autorise moteurs de recherche et robots IA, déclare le sitemap
sitemap.xml       Plan du site pour Google (Search Console)
llms.txt          Résumé du site pour les assistants IA
assets/
  favicon.svg
  fonts/          Police Outfit (woff2) + outfit.css
  logo-endgo.svg
  img/            Photos de chantier (JPEG, 1600 px max)
.nojekyll         Désactive le traitement Jekyll de GitHub Pages
```

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (par ex. `endgo-site`) et y pousser le contenu de ce dossier à la racine.
2. Dans le dépôt : **Settings → Pages → Build and deployment**, choisir *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Le site est publié sur `https://<compte>.github.io/endgo-site/`.

## Brancher le domaine endgo.co

1. **Settings → Pages → Custom domain** : saisir `www.endgo.co` (GitHub crée un fichier `CNAME`).
2. Chez le registrar du domaine, créer :
   - un enregistrement `CNAME` : `www` → `<compte>.github.io`
   - pour le domaine nu `endgo.co`, quatre enregistrements `A` vers `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Une fois le DNS propagé, cocher **Enforce HTTPS**.

## Référencement

Les URL de `sitemap.xml`, `robots.txt`, `llms.txt` et les balises `canonical` utilisent `https://www.endgo.co/`. Si le site est publié sur une autre adresse, les mettre à jour.

Après la mise en ligne, déclarer `https://www.endgo.co/sitemap.xml` dans Google Search Console (Sitemaps).
