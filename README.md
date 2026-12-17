# Site de LinksDrive Holding S.à r.l.

Une seule page, sans cookie, sans formulaire, sans outil de suivi. Hébergée gratuitement par GitHub Pages.

## Modifier le site

1. Modifier `index.html` (tout le texte est dans ce fichier).
2. Enregistrer, puis publier :

```bash
git add index.html && git commit -m "Mise à jour du site" && git push
```

La nouvelle version est en ligne une à deux minutes après le `git push`.

## Adresse du site

- Adresse GitHub, active dès la création : https://sacha-nemo.github.io/linksdrive-holding-website/
- Adresse principale : https://www.linksdriveholding.com (depuis le 17/12/2026). https://linksdriveholding.com et l'adresse GitHub y redirigent.

## Domaine linksdriveholding.com (relié le 17/12/2026)

Le domaine est enregistré chez Squarespace Domains (achat par Google Workspace, compte sacha@linksdriveholding.com). Dans Squarespace Domains, rubrique DNS du domaine :

1. Supprimer le groupe « Squarespace Defaults » (quatre enregistrements A en 198.x et le CNAME `www` vers `ext-sq.squarespace.com`).
2. Ajouter quatre enregistrements A pour l'hôte `@` : `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Ajouter un CNAME pour l'hôte `www` vers `sacha-nemo.github.io`.
4. Ne pas toucher aux enregistrements Google (MX `smtp.google.com` et TXT `v=spf1 include:_spf.google.com ~all`) : ce sont eux qui font fonctionner la messagerie.

Ensuite, côté GitHub : fichier `CNAME` contenant `www.linksdriveholding.com` (adresse principale ; le domaine nu redirige vers www), puis activation de HTTPS dans Settings > Pages (le certificat arrive en une heure au plus).

## Confidentialité

- Les commits de ce dépôt utilisent l'adresse anonyme GitHub (`…@users.noreply.github.com`), jamais une adresse Cblindspot.
- Le dépôt est public : GitHub Pages gratuit l'exige. Il ne contient que le site lui-même.
