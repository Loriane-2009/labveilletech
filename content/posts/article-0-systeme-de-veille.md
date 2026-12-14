---
title: "Mon système de veille, mes abonnements, ma routine"
date: 2026-12-14T08:00:00+01:00
draft: false
slug: systeme-de-veille
description: "Comment j'organise ma veille : mes sources, mes outils et ma routine."
summary: "Comment j'organise ma veille : mes sources, mes outils et ma routine."
tags:
  - veille
  - outils
categories:
  - Méthode
---

Ma veille porte sur une question : **comment l'IA transforme-t-elle l'audit et la conception d'interfaces, et que peut-elle apporter aux applications utilisées en contexte outdoor ?** Pour y répondre sans me noyer dans les annonces, j'ai construit un système simple : j'écoute large, je trie vite, j'analyse peu de signaux mais à fond, je les classe, puis je vérifie dans le temps s'ils tiennent. Cet article décrit mes sources, mes outils et ma routine.

## Mes canaux de veille

![Carte mentale de mes canaux de veille autour du thème IA × UX/UI × outdoor : plateformes et communautés, sources officielles, événements, magazines et blogs, Reddit, sources pour percer la bulle, podcasts et vidéos, presse, personnalités, recherche, outils IA, apps outdoor, et sources francophones et suisses](/images/canaux-de-veille.png)

J'écoute 13 types de canaux. Les sources officielles des entreprises (Figma, Komoot, AllTrails, Strava) me donnent les **signaux forts** : annonces, lancements, chiffres. Les blogs, les podcasts et les personnalités m'apportent l'analyse et les débats, souvent les premiers **signaux faibles**. Reddit et les avis sur les stores me montrent ce que vivent vraiment les utilisateurs. Enfin, les apps outdoor suisses (swisstopo, MétéoSuisse, la Rega, White Risk) me gardent ancrée dans mon terrain.

J'ai aussi ajouté des sources en français et des communautés suisses : les podcasts *Un poil d'UX* et *Parlons Design*, le blog de Stéphanie Walter, le Blog du Modérateur, l'association UX Schweiz et les communautés romandes UX Binch, IxDF Genève et IxDA Romandie. Elles me donnent un regard francophone sur l'UX et me relient à la scène professionnelle suisse, là où je chercherai mon futur poste.

## Mes outils

| Outil | Son rôle | Pourquoi lui |
|---|---|---|
| [Feeder](https://feeder.co) | Regrouper toutes mes sources au même endroit | Il réunit newsletters, sites, subreddits, comptes Mastodon, chaînes YouTube et mes Google Alertes, sans que j'aie à gérer de flux RSS. La version gratuite suit jusqu'à 200 sources. |
| [Karakeep](https://karakeep.app) | Mettre de côté ce qui passe le premier tri | Gratuit, open source et auto-hébergé : mes archives restent chez moi. |
| [Obsidian](https://obsidian.md) | Écrire mes fiches et relier mes signaux entre eux | Mes notes sont de simples fichiers Markdown, comme ce blog, et les liens entre notes montrent quels signaux se répondent. |
| [Hugo](https://gohugo.io) | Publier mes analyses | Le blog que vous lisez. |

J'ai choisi ces outils selon trois critères : ils regroupent plusieurs canaux, ils me laissent **exporter** mes données, et ils sont **ouverts** (formats standards, open source quand c'est possible). Si un service ferme, comme Pocket en 2025, je ne perds rien.

## Ma stratégie, étape par étape

### 1. Écouter

Tout arrive dans Feeder : les newsletters (UX Collective, Smashing Magazine…), les newsrooms des entreprises, 7 subreddits UX et outdoor, les hashtags Mastodon *#UXDesign* et *#a11y*, et mes Google Alertes sur « Figma AI », « AI UX audit », « synthetic users », « Komoot AI », « AllTrails AI » et « Strava AI ». Je suis les personnalités sur LinkedIn, et j'écoute les podcasts pendant mes trajets ou mes sorties.

Une fois par mois, je fais le ménage : je retire les sources qui font trop de bruit et j'en ajoute une nouvelle.

### 2. Trier

Chaque élément passe trois questions. Si une réponse est non, je ne le garde pas :

1. Est-ce que ça touche ma question (IA × audit ou conception d'UI × outdoor) ?
2. Est-ce nouveau, ou est-ce que ça ajoute un fait à ce que je sais déjà ?
3. La source est-elle identifiable et fiable ?

Ce que je garde part dans Karakeep, étiqueté tout de suite **signal fort** (annonce officielle, chiffres) ou **signal faible** (opinion, premier indice).

### 3. Analyser

Pour chaque signal retenu, je remplis une fiche en cinq points : la source, le signal en bref, ce qu'il permet d'affirmer, ce qu'il **ne** permet **pas** d'affirmer, et son lien avec ma question. Le quatrième point est le plus important : il m'oblige à séparer les faits des promesses.

### 4. Classer

Mes fiches vont dans Obsidian. Chacune reçoit **une seule catégorie**, les mêmes que sur ce blog (*Méthode*, *Audit UX*, *Conception d'UI*, *Apps outdoor*), et autant de tags libres que nécessaire (*Figma*, *accessibilité*, *Komoot*, *signal-faible*…). Les liens entre notes me montrent quels signaux se répondent.

### 5. Mettre à l'épreuve du temps

Une fois par mois, je relis mes fiches. Pour chaque signal faible, je note s'il s'est confirmé, s'il a évolué ou s'il est retombé. Un signal qui tient plusieurs mois mérite un article.

### 6. Exploiter

Les meilleurs signaux deviennent des articles d'analyse sur ce blog ou des présentations en classe. À plus long terme, ils nourrissent mon portfolio et mon travail de Bachelor.

## Ma routine

| Quand | Quoi | Combien de temps |
|---|---|---|
| Chaque jour | Parcourir Feeder et trier | environ 15 minutes |
| Chaque semaine | Analyser et classer les signaux retenus | environ 1 heure |
| Chaque mois | Faire le ménage dans mes sources et relire mes fiches | environ 1 heure |

## Percer ma bulle de filtre

Mon principal risque, c'est une bulle « pro-IA, côté outils ». Les éditeurs de logiciels et les designers enthousiastes publient beaucoup, et les algorithmes me montrent surtout ce qui ressemble à ce que je lis déjà. J'ai donc prévu quatre contrepoids.

- **Des voix critiques face aux voix enthousiastes.** Je suis Jakob Nielsen ([UX Tigers](https://www.uxtigers.com)), très favorable à l'IA, mais aussi le [Baymard Institute](https://baymard.com/blog/ai-heuristic-evaluations), qui demande que les outils d'audit IA publient leur taux de précision.
- **Les utilisateurs, pas seulement les experts.** Les subreddits r/Garmin et r/Strava et les avis sur l'App Store et Google Play montrent les problèmes que les gens rencontrent vraiment avec leurs apps.
- **Des sources sans lien avec l'IA.** Je suis les apps et les marques outdoor (swisstopo, MétéoSuisse, la Rega, White Risk…), pour ne pas voir mon terrain uniquement à travers les outils.
- **Le test sur de vraies apps (« IRL check »).** Je passe les outils d'audit IA sur des apps outdoor et je compare leurs résultats à mon propre regard de designer.
