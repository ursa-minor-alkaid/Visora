<p align="center">
  <img src="assets/ars-graphica-icon.svg" alt="Ars Graphica icon" width="120">
</p>

<h1 align="center"><i>Visora</i></h1>

<p align="center">
  <img alt="Agent Plugins 1.0" src="https://img.shields.io/badge/Agent%20Plugins-1.0-2f6feb">
  <img alt="version 0.2.1" src="https://img.shields.io/badge/version-0.2.1-3fb950">
  <img alt="1 skill" src="https://img.shields.io/badge/skills-1-8957e5">
  <img alt="2 commands" src="https://img.shields.io/badge/commands-2-ff9f1c">
</p>

<p align="center"><a href="../README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | Français</p>

Extension de graphiques et de visualisation de documents organisée selon la disposition Agent Plugins 1.0. Elle réunit une compétence, ArsGraphica, incluse comme sous-module Git et conservant son propre dépôt ainsi que l'historique complet de ses commits, et deux commandes slash qui convertissent du Markdown en pages HTML autonomes.

## Composants

### Compétences

| Compétence | Rôle | Point d'entrée |
|---|---|---|
| ArsGraphica | Génération de figures précises : description textuelle vers SVG statique autonome, réplique SVG à partir d'une image, SVG vers PNG haute résolution | `skills/arsgraphica/SKILL.md` |

<p align="center">
  <img src="assets/ars-graphica-specimen.svg" alt="Ars Graphica specimen plate: workflow, figure types, and five color palettes" width="820">
</p>

À partir d'une description textuelle ou d'une image, produit un fichier SVG statique autonome. Des contraintes textuelles garantissent le positionnement exact du texte, l'alignement des éléments et le sens correct des flèches, ce qui supprime les décalages de détail fréquents dans les SVG de diagrammes. Le budget de spécification est concentré sur la précision du dessin.

- **Description textuelle → SVG** (`references/text-to-figure.md`) : analyse la description et détermine le type de figure (processus, séquence, données, mécanisme, comparaison, architecture), puis organise la structure selon les règles de composition de ce type ; pose des questions lorsque des données indispensables manquent et n'invente aucune donnée
- **Image → réplique SVG** (`references/image-replication.md`) : reconstruit la figure après quatre étapes d'analyse, à savoir reconnaissance de la disposition, inventaire des éléments, extraction des couleurs et mesure des proportions ; la disposition, les textes, les connecteurs et les couleurs doivent correspondre à l'original, seuls la police et les ornements mineurs pouvant être normalisés
- **SVG → PNG haute résolution** (`scripts/export-png.mjs`) : rastérise un SVG à la demande en PNG 3×, directement intégrable dans des documents, des articles et des présentations

#### Activation

Saisir `/ars`, ou formuler une instruction explicite de dessin ou de réplique. Une commande explicite vaut intention ; la compétence n'évalue jamais si le contenu mérite une visualisation et n'effectue aucun routage par scénario.

#### Export PNG

Recourir à `scripts/export-png.mjs` lorsqu'une image bitmap est nécessaire à partir d'un SVG. Le script effectue le rendu par le Chrome ou Edge local en mode sans interface et n'ajoute aucune dépendance npm.

```bash
node scripts/export-png.mjs figure.svg
node scripts/export-png.mjs figure.svg figure@300dpi.png --dpi=300
node scripts/export-png.mjs figure.svg --width=1950
node scripts/export-png.mjs figure.svg --white-bg
```

- 3× par défaut : un canevas de 960 de large produit une image de 2880 px de large, soit environ 443 ppp pour une largeur d'impression de 6,5 po
- Les paramètres de facteur `--scale` / `--dpi` / `--width` / `--height` s'appliquent un seul à la fois ; `--dpi` est converti sur la base de 96 DPI CSS
- Fond transparent par défaut (canal transparent lorsque le SVG n'a pas de fond) ; ajouter `--white-bg` uniquement pour un fond blanc
- Sans chemin de sortie, le PNG est écrit dans le même dossier que le SVG et sous le même nom
- Environnement : Node 22+, avec Chrome ou Edge installé localement ; utiliser `--browser=<path>` si le navigateur se trouve à un emplacement non standard

#### Sortie

**Artefacts SVG**

- L'artefact est un fichier `.svg` autonome complet (UTF-8), écrit au chemin indiqué ; à défaut, dans le répertoire de travail courant
- Largeur de canevas par défaut : 960 ; le canevas est déduit de la boîte englobante du contenu augmentée d'une marge identique sur les quatre côtés (`W = cw + 2M`, `H = ch + 2M`), une dimension explicite primant sur ce calcul ; le fichier contient `<title>` et `<desc>`
- Marge identique M sur les quatre côtés (≥ 28, multiple de 4), recalculée côté par côté sur la boîte englobante du contenu avant la sortie
- Couleurs toujours exprimées en `var(--token)` ; les déclarations de tokens figurent dans le sélecteur `svg {}` du premier bloc `<style>`
- Sortie purement statique : aucun `<script>`, aucun attribut d'événement, aucune référence CDN, aucune bibliothèque externe, aucune coque de page HTML

**Palette**

Changement : remplacer les tokens de couleur du bloc de déclaration par la série complète de valeurs de la palette retenue ; les cinq palettes sémantiques partagent les mêmes rôles.

| Palette | Composition des teintes | Usage type |
| --- | --- | --- |
| Bleu brume et avoine (par défaut) | Accent bleu-gris + accent secondaire avoine | Valeur par défaut générale : organigrammes, schémas d'architecture, graphiques de données ; figures d'articles, documentation technique |
| Vert haricot et terre cuite | Accent vert-gris + accent secondaire terre cuite | Sciences de la vie, médecine, sciences cognitives |
| Violet froid et rose fumé | Accent violet froid + accent secondaire rose fumé | Cadres théoriques, structures conceptuelles ; mathématiques et physique ; logique, philosophie analytique et domaines voisins |
| Sable chaud et orange écarlate | Accent orange écarlate + accent secondaire sable chaud | Processus d'ingénierie ; procédures et opérations pratiques ; contenus liés à l'action |
| Ocre et citron | Accent ocre + accent secondaire citron | Philosophie, linguistique ; histoire, géographie ; littérature, sciences sociales ; bibliographie ; présentations en sciences humaines |

La réplique d'image conserve fidèlement les couleurs de l'original par défaut ; l'instruction « utiliser ma palette » projette les rôles sur le cadre de tokens.

### Commandes

| Commande | Rôle | Définition |
|---|---|---|
| `/Md2Roadmap` | Convertit des tâches Markdown en liste de tâches à tableau déplaçable, en HTML autonome | `commands/Md2Roadmap.md` |
| `/Md2Mindmap` | Convertit du Markdown en carte mentale interactive, en HTML autonome | `commands/Md2Mindmap.md` |

## Arborescence

```text
Visora/
├── plugin.json
├── .gitmodules
├── AGENTS.md                # contraintes de collaboration
├── commands/                # commandes slash
│   ├── Md2Roadmap.md
│   └── Md2Mindmap.md
├── skills/
│   └── arsgraphica/         # sous-module Git
│       ├── SKILL.md
│       ├── references/
│       ├── tokens/
│       ├── scripts/
│       └── examples/
├── docs/                    # documentation : traductions et figures
│   ├── README.zh-CN.md
│   ├── README.fr.md
│   ├── assets/              # figures du README
│   │   ├── ars-graphica-icon.svg
│   │   └── ars-graphica-specimen.svg
│   └── 设计风格参考网站.md
├── demos/                   # exemples de commandes slash
│   ├── md2mindmap-demo.md   # entrée d'exemple pour la carte mentale
│   ├── md2mindmap-demo.html # sortie d'exemple de la carte mentale
│   ├── md2roadmap-demo.md   # entrée d'exemple pour le tableau de tâches
│   └── md2roadmap-demo.html # sortie d'exemple du tableau de tâches
├── README.md
├── ROADMAP.md
└── .gitignore
```

## Utilisation

- Clonage avec les sous-modules : `git clone --recurse-submodules https://github.com/ursa-minor-alkaid/Visora.git`
- Dépôt déjà cloné : `git submodule update --init --recursive`
- Chargement par le client : lire `plugin.json` à la racine, parcourir les sous-répertoires directs de `skills/` et traiter tout répertoire contenant `SKILL.md` comme une compétence ; chaque `.md` de `commands/` est traité comme une commande slash.
- Mise à jour du sous-module : valider et pousser dans `skills/arsgraphica`, puis exécuter `git add skills/arsgraphica` dans ce dépôt et valider le gitlink mis à jour.
- Distribution : les archives source générées par GitHub n'incluent pas le contenu des sous-modules. Les paquets de version doivent être construits depuis une copie de travail dont les sous-modules sont initialisés.

## Dépendances

- ArsGraphica : la génération de SVG n'entraîne aucune dépendance d'exécution.
- `scripts/export-png.mjs` : Node 22+ ; Chrome ou Edge installé localement ; aucune dépendance npm.
