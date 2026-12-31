# My Little Nightmare — Le dossier Black

Archive fictionnelle consacrée à **Black**, le dieu des cauchemars.

Site statique extrait de la version originale : https://mylittlenm-zzeo4fam.manus.space/

## Démo (GitHub Pages)

Après activation des GitHub Pages (Settings → Pages → Source: Deploy from a branch → main / root) :

**https://diamond89000a-hash.github.io/my-little-nightmare-site/**

## Lancer en local

```bash
npx serve .
# ou
python -m http.server 8080
```

## Notes importantes

- Certaines vidéos très lourdes (>40 Mo) ont été exclues du dépôt à cause des limites de taille de fichiers GitHub.
- Le site est une SPA. Le fichier `404.html` (copie de `index.html`) permet au routage côté client de fonctionner correctement sur GitHub Pages.
- Les assets d’origine Manus (analytics, éditeur, etc.) ont été retirés.
