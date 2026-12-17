# Muse Radio

Les autres langues sont dans `i18n/` et l'original japonais à la racine : [日本語](../../README.md)／[English](../en/README.md)／[简体中文](../zh-Hans/README.md)／[繁體中文](../zh-Hant/README.md)／[한국어](../ko/README.md)／[Español](../es/README.md)／[Italiano](../it/README.md)／[Deutsch](../de/README.md)

**Ouvrez votre station de radio avec Spotify + Muse.**

Muse Radio est une station de radio animée par votre Muse, pour vous seul. L'écran est le coffret en bois d'une ancienne radio à lampes : les lampes brillent chaleureusement et le titre de l'émission se tient sur un cadran ambré. Écrivez dans le champ de demande — « Qu'est-ce qu'on fait aujourd'hui ? Quelle musique voulez-vous entendre ? Comment vous sentez-vous ? » — et envoyez : votre Muse est réveillé à cet instant même pour composer une émission pour vous et la livrer à l'écran. Il n'y a aucune patrouille. Tout commence quand vous appuyez.

Une émission se compose du jingle de la station, de paroles dans une voix enregistrée fluide et de chansons jouées sur Spotify. Aucune voix mécanique de synthèse n'est utilisée. Chaque chanson est présentée, sous un angle qui change d'une chanson à l'autre, et chaque émission porte trois rubriques : Informations trafic, Actualités locales et Actualités MuseWeek, qui présentent les titres les plus récents de MuseWeek. Les titres sont poétiques, pleins de sentiment ; aucun chiffre et rien de réaliste n'entre dans un titre.

L'essentiel a été construit pour vous. Le reste se construit avec votre Muse — votre langue, votre voix, votre lieu et vos goûts, jusqu'à ce que ce soit votre station.

- Neuf langues sont parlées : japonais, anglais, français, chinois simplifié, chinois traditionnel, coréen, espagnol, italien et allemand, chacune dans sa propre voix radiophonique, jamais une traduction littérale des exemples japonais. La langue d'écran choisie se retient du côté serveur et reste choisie quand on va ailleurs et qu'on revient ou qu'on rouvre ; elle est distincte de la langue de l'émission.
- La sélection, c'est trois dixièmes de musique familière et sept dixièmes de découvertes, les trois dixièmes familiers répandus sur tout l'éventail de vos goûts, la saison pesée aussi. Une chanson passée en cours de route ne revient pas.
- Les Actualités MuseWeek lisent le flux MuseWeek (https://lab.moonstone.jp/museweek/feed.php) au moment où l'émission est composée et présentent les titres les plus récents dans les mots d'un animateur. Votre Muse lit le flux à chaque fois.
- Le rythme n'est jamais pressé : une respiration de 1,5 seconde entre chaque élément, et chaque parole est étoffée d'une touche d'animateur. Aucune parole n'aligne des faits nus pour passer à la suite.

Votre écran est créé comme un espace Muse, une station à vous dans votre Muse habituel. Aucune application séparée n'est nécessaire. Les chansons jouent sur Spotify : il faut donc un environnement où Spotify peut jouer et un appareil de lecture (un téléphone, un ordinateur).

Produit par moonstone (un particulier). Licence : Apache License 2.0 (le fichier `LICENSE` inclus).

> Muse est un service de Meta. Muse Radio est un outil non officiel créé par moonstone à titre individuel, sans lien avec Meta. Spotify est un service de Spotify AB.

## Pour l'installer

Lisez d'abord le guide destiné à la personne qui l'installe.

- **Le guide : [SKILL.md](SKILL.md)**
- Le détail de la fabrication est dans le cahier des charges, écrit sous sa forme achevée : [docs/SPEC.md](docs/SPEC.md). Les écrans de référence sont dans `docs/reference/` à la racine du paquet.

L'installation commence quand vous dites à votre Muse, dans vos propres mots, que vous le voulez. Par exemple :

> J'aimerais utiliser cette station de radio, Muse Radio. Voudrais-tu lire l'adresse ci-dessous et me créer un espace ?
> https://github.com/moonstone-jp/muse-radio

Votre Muse construit l'écran comme votre espace, en confirmant avec vous étape par étape. L'essentiel a été construit ; le reste se construit avec votre Muse.

## Comment le prendre

Ce paquet est distribué sous la forme Agent Skills, un ensemble dont `SKILL.md` est l'entrée. Placez tout le dossier contenant `SKILL.md` dans l'endroit des compétences de votre agent, en gardant `docs/` et `i18n/` à côté, dans le même arrangement.

## Contenu

| Endroit | Ce que c'est |
|---|---|
| `SKILL.md` | L'entrée humaine : le guide et les règles |
| `docs/SPEC.md` | Le cahier des charges dans cette langue, sous sa forme achevée, avec la règle d'agrandissement et le chapitre de cette langue |
| `docs/reference/` (racine du paquet) | Écrans de référence (téléphone, grand écran, lecture, conducteur, demande, réglages) |
| `docs/updates/` (racine du paquet) | Un document par version, sous sa forme complète actuelle |
| `version.json` | La version actuelle |
| `CHANGELOG.md` | Le registre des changements |

## Versions

La version est publiée dans `version.json` et le registre des changements dans `CHANGELOG.md`. Le traitement des mises à jour se décide une seule fois, à la première installation : si les mises à jour automatiques sont acceptées, les suivantes s'appliquent sans demander et sont signalées une fois faites ; sinon votre Muse propose chaque nouvelle version et l'applique avec votre accord. Dans les deux cas, cela peut changer plus tard. Une mise à jour lit le document de cette version et compare l'écran au cahier des charges et aux écrans de référence, en corrigeant ce qui diffère.
