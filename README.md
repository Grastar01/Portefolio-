# GracIA · The Interactive Index

Le portfolio de Gracia Padonou, déguisé en conversation.

## Lancer le projet

```bash
npm install
npm run dev      # développement, http://localhost:5173
npm run build    # version de production dans dist/
```

Le dossier `dist/` est un site statique : il se déploie tel quel sur Netlify, Vercel ou GitHub Pages.

## Où est le contenu

Tout le contenu est dans **`src/content/data.ts`**. Aucune autre partie du site n'invente de texte.

- Une valeur qui commence par `TODO:` s'affiche en bleu, avec la mention « À compléter ». Pour la remplir, remplacez le texte entier, `TODO:` compris.
- Les visuels sont dans `public/canva/`. Ce sont des aperçus des pages du portfolio Canva (376 px de large). Pour des images plus nettes, exportez les pages depuis Canva et remplacez les fichiers en gardant les mêmes noms.
- Pour un visuel encore vide (`{ caption: "…" }`), déposez l'image dans `public/` et ajoutez `src: "dossier/fichier.jpg"`.
- CV : déposez `public/cv-gracia-padonou.pdf`, puis passez `contact.cv.available` à `true`.

## Le moteur de conversation

- `src/engine/localEngine.ts` : intentions par mots-clés et réponses rédigées. Aucune IA générative.
- `src/engine/search.ts` : la recherche transversale (projet, compétence, secteur, outil, mission).
- `src/engine/remoteEngine.ts` : branchement prévu pour une vraie IA. Définissez `VITE_GRACIA_API_URL` dans `.env.local`, vers une route serveur qui reçoit `{ query, context }` et renvoie un objet `GResponse` (voir `src/engine/types.ts`). La clé de l'API d'IA reste côté serveur. En cas d'erreur, le site retombe sur le moteur local.

## Raccourcis

- `/` ouvre l'index et la recherche
- `Échap` ferme l'index ou une fiche
- `Entrée` envoie, `Maj+Entrée` va à la ligne
