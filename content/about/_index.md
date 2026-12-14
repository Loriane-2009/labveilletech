---
title: "À propos"
layout: "about"
summary: "Mon ikigai, mon domaine de veille, mes taxonomies et la fabrication de ce site"
---

## À propos de moi

Je m'appelle Loriane, j'étudie l'Ingénierie des médias à la HEIG-VD.

## Mon ikigai

*À compléter : ikigai pro et ikigai perso.*

## Mon domaine de veille

**Comment l'IA transforme-t-elle l'audit et la conception d'interfaces, et que peut-elle apporter aux applications utilisées en contexte outdoor ?**

*À compléter : domaines, sous-domaines, mots-clés, lien avec mon futur métier.*

## Mes taxonomies

Pour classer mes articles, j'utilise le système de **taxonomies intégré à Hugo**. Je déclare dans la configuration du site les types de classement que je veux utiliser :

```yaml
taxonomies:
  category: categories
  tag: tags
```

Ensuite, il me suffit d'indiquer les catégories et les tags dans l'en-tête de chaque article. Hugo génère alors automatiquement une page par catégorie et par tag, qui liste tous les articles concernés. Je n'ai rien à maintenir à la main.

J'utilise deux niveaux de classement :

- **Les catégories**, pour les grandes familles de ma veille (un article = une catégorie) :
  - *Méthode* : mon système de veille, mes outils, ma routine
  - *Audit UX* : l'IA au service de l'évaluation des interfaces
  - *Conception d'UI* : l'IA dans la création d'interfaces
  - *Apps outdoor* : mon terrain d'application (trail, randonnée, montagne)
- **Les tags**, pour les mots-clés plus fins (plusieurs par article) : outils, entreprises, technologies… par exemple *Figma*, *LLM*, *accessibilité*, *Komoot*.

Tous les articles sont accessibles par [catégories](/labveilletech/categories/) et par [tags](/labveilletech/tags/).

## Comment j'ai fait ce site

Ce site est généré avec [Hugo](https://gohugo.io), un générateur de sites statiques : j'écris mes articles en Markdown, Hugo les transforme en pages HTML. Le code est sur [GitHub](https://github.com/Loriane-2009/labveilletech) et, à chaque modification, une GitHub Action reconstruit le site et le publie sur GitHub Pages.

### Le choix du thème : Hugo Narrow

J'ai choisi le thème [Hugo Narrow](https://github.com/tom2almighty/hugo-narrow) après avoir comparé plusieurs thèmes de blog (Lightbi, Hugo Profile, Qubt, Toha) selon les critères vus en cours.

**Cohérence avec mon domaine.** Ma veille porte sur l'UX/UI : je voulais un design épuré, centré sur la lisibilité, qui laisse la place au contenu. Hugo Narrow propose une mise en page sobre, un mode sombre, un réglage de la largeur du texte et plusieurs **thèmes de couleur modifiables**, ce qui me permet d'utiliser une palette qui évoque l'outdoor.

**Fonctionnalités déjà intégrées.** Le thème gère nativement les catégories et les tags, le **flux RSS**, la recherche, la table des matières, la coloration du code et les schémas Mermaid. Je n'ai pas eu à développer ces fonctions moi-même.

**Activité du projet** *(chiffres relevés le 14 décembre 2026)* :

| Critère | Hugo Narrow |
|---|---|
| Dernière mise à jour | 8 novembre 2026 (version 2.1.4) |
| Commits depuis septembre 2026 | 121 |
| Création du projet | juin 2025 |
| Popularité | 231 étoiles, 51 forks |
| Contributeurs | 11 |
| Licence | AGPL-3.0 |

Le projet est récent et très actif. Son point faible : il repose presque entièrement sur son auteur (460 commits sur 480), les autres contributeurs n'ayant fait que de petites corrections. Si l'auteur arrête, le thème ne sera plus maintenu.

**Dépendances.** Le thème est construit avec Tailwind CSS 4. Ses outils de développement (Tailwind, Biome, etc., 6 dépendances npm) ne servent qu'à recompiler le CSS. Comme le CSS est déjà compilé dans le thème, **je peux l'utiliser sans installer Node.js** : seul Hugo est nécessaire. Il faudra Node uniquement si je modifie les templates avec de nouvelles classes Tailwind.

**Compatibilité.** Le thème demande Hugo Extended 0.165 ou plus récent. La version utilisée dans le workflow du cours (0.119) était trop ancienne : j'ai mis à jour Hugo en local et dans la GitHub Action (0.172.2).

### Installation

J'ai téléchargé le thème en zip et je l'ai placé dans le dossier `themes/`, plutôt que de l'ajouter comme sous-module git. Le thème fait ainsi partie de mon dépôt et je peux le personnaliser librement. Pour ne pas modifier directement les fichiers du thème, je place mes personnalisations dans les dossiers `layouts/` et `assets/` de mon site, qui sont prioritaires.
