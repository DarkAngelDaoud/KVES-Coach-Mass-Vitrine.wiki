# Fonctionnement

| Fichier | Rôle |
|---|---|
| `index.html`, `style.css`, `anim.js` | La page vitrine (CSP stricte : seuls le site et GoatCounter sont autorisés) |
| `img/`, `video/` | Captures, logos, vidéo de présentation |
| `tableau-de-bord.html`, `tdb.js`, `tdb.css` | Tableau de bord, déchiffré dans le navigateur |
| `data.json` | Statistiques chiffrées |
| `.github/workflows/statistiques.yml` | Mise à jour des statistiques (planning GitHub deux fois par heure + à chaque modification) |
| `.github/scripts/chiffrer-stats.js` | Chiffrement ; ne réécrit `data.json` que si les chiffres changent |
| `.github/workflows/codeql.yml` | Analyse de sécurité à chaque modification et chaque lundi |
| `.github/dependabot.yml` | Mises à jour hebdomadaires des actions GitHub |

## Sécurité du dépôt
Détection des secrets et protection à l'envoi, signalement privé de failles, règle **Protection main**, suppression automatique des branches fusionnées.
