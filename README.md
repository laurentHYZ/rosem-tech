# ROSEM TECH — site vitrine

Site de présentation de ROSEM TECH : accompagnement des PME et ETI dans leur transition
numérique et l'adoption de l'IA.

- Production : https://rosem-tech.apps.blueocean.monster
- GitHub Pages : https://laurenthyz.github.io/rosem-tech/

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Tout le site — HTML, CSS, JS, trois langues, trois thèmes |
| `img/founder.jpg` | Portrait du fondateur (recadré 4:5) |
| `img/meeting.jpg` | Rendez-vous client, format paysage 3:2 |
| `img/meeting-detail.jpg` | Détail main + document, utilisé dans la section « Sur le terrain » |
| `nginx.conf` | Cache, gzip, refus des fichiers cachés |
| `Dockerfile` | Image nginx, copie `index.html` et `img/` |

## Langues

Français par défaut, puis **English** et **Русский**. Le sélecteur est en haut à droite ; le choix
est mémorisé dans `localStorage` (`rosem-lang`). Tout le texte vit dans l'objet `I18N` en bas de
`index.html` — une clé par bloc de texte, et une liste de navigation par langue.

Pour ajouter une langue : dupliquer le bloc `fr` dans `I18N`, le traduire, puis l'ajouter à
`LANGS` (le sélecteur se remplit tout seul).

## Thèmes

Trois palettes sombres issues de la famille « océan » déjà utilisée sur les autres sites :
**Abyss** (défaut), **Lagoon**, **Drift**. Elles sont déclarées en blocs `html[data-theme="…"]` et
pilotées par les jetons `--bg`, `--bg2`, `--ink`, `--muted`, `--accent`, `--warm`, `--line`,
`--glow`. Choix mémorisé dans `localStorage` (`rosem-theme`).

## À remplacer avant mise en ligne réelle

Ces éléments sont des **espaces réservés** — le site est une maquette fonctionnelle :

- **Courriel** `contact@rosem-tech.fr` (liens `mailto:` dans la section contact) : mettre
  l'adresse réelle, ou brancher un formulaire sur un service d'envoi.
- **Nom du fondateur** : la section « Le fondateur » est signée « Fondateur & consultant — ROSEM
  TECH ». Ajouter le prénom/nom et la fonction exacte.
- **Mentions légales / confidentialité** : le lien du pied de page est décoratif ; toute mise en
  ligne publique en France demande une page de mentions légales.
- **Statistiques clients** : volontairement absentes, pour ne rien inventer. Ajouter des chiffres
  réels (nombre de missions, secteurs, résultats) renforcerait beaucoup la page.

## Lancer en local

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Déployer

- **Coolify** : build Docker depuis `main`, domaine `rosem-tech.apps.blueocean.monster`
- **GitHub Pages** : `main` / racine

```bash
docker build -t rosem-tech . && docker run --rm -p 8080:80 rosem-tech
```
