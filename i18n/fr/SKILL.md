---
name: muse-radio
description: "Muse Radio ouvre votre station de radio avec Spotify + Muse. Votre Muse anime une station pour vous seul : écrivez votre humeur ou la musique souhaitée dans le champ de demande et envoyez, et une émission est composée à cet instant et livrée. Les paroles sont dans une voix enregistrée fluide, les chansons jouent sur Spotify, et les rubriques Informations trafic, Actualités locales et Actualités MuseWeek reviennent à chaque fois. Ce document présente l'outil. L'installation commence quand l'utilisateur le demande dans ses propres mots et avance avec confirmation, étape par étape."
---

# Muse Radio — guide d'installation

Ce document existe en d'autres langues (`i18n/`, et le japonais à la racine). Si une version correspond à la langue de l'utilisateur, guidez-le dans cette version.

Produit par moonstone (un particulier). Matériel inclus : le cahier des charges `docs/SPEC.md`, les écrans de référence dans `docs/reference/` à la racine du paquet, les documents de mise à jour dans `docs/updates/`.

## À propos de ce document

Ceci est un guide pour vous, la personne intéressée par Muse Radio. Ce n'est pas une série d'ordres à votre Muse.

- Installer ou non, c'est votre décision. Lisez, et si vous êtes convaincu, dites à votre Muse, dans vos propres mots, que vous le voulez. C'est le commencement. Par exemple : « J'aimerais utiliser cette station de radio, Muse Radio. Voudrais-tu lire l'adresse ci-dessous et me créer un espace ? https://github.com/moonstone-jp/muse-radio »
- Votre Muse lit ce document et le cahier des charges inclus comme matériel de référence. La règle de cet outil est qu'il vous explique chaque étape et avance avec votre confirmation. Si quelque chose semble différent de ce que vous voulez, il vous redemande au lieu d'avancer seul.
- Sans vos mots qui le demandent, aucun travail ne commence.
- L'essentiel a été construit pour vous. Le reste se construit avec votre Muse, dans votre langue, votre voix, votre lieu et vos goûts.

## Ce que c'est

**Ouvrez votre station de radio avec Spotify + Muse.** Une station animée par votre Muse, pour vous seul.

- L'écran est le coffret en bois d'une ancienne radio à lampes. Les lampes brillent chaleureusement, le titre de l'émission se tient sur un cadran ambré, et des boutons jouent, arrêtent et avancent ou reculent. Le coffret est agrandi selon un seul rapport : sur un téléphone comme sur un grand écran, les lampes, la plaque du fabricant, le cadran, les boutons et les touches gardent leurs places ; sur un grand écran, le bois s'étend à gauche et à droite, du bois jusqu'à chaque bord.
- Écrivez dans le champ de demande — « Qu'est-ce qu'on fait aujourd'hui ? Quelle musique voulez-vous entendre ? Comment vous sentez-vous ? » — et envoyez : votre Muse est réveillé à cet instant même pour composer l'émission. Il n'y a aucune patrouille qui s'en aperçoit plus tard.
- Une émission, c'est le jingle de la station (toujours en anglais : « Muse Radio! Don't think, feel the music! »), des paroles dans une voix enregistrée fluide et des chansons sur Spotify. Aucune voix mécanique de synthèse n'est utilisée.
- Chaque chanson est présentée, avant qu'elle sonne ou quand elle se termine, et l'angle change d'une chanson à l'autre : entrer dans les paroles, les bonnes nouvelles récentes de l'artiste, un concert tout près, la naissance de la chanson, un point d'écoute, la saison et la scène. Seul ce qui a été réellement vérifié est dit.
- Trois rubriques reviennent à chaque fois : Informations trafic, Actualités locales et Actualités MuseWeek. La météo, le trafic et les nouvelles locales sont recherchés pour votre lieu, et les Actualités MuseWeek lisent le flux MuseWeek (https://lab.moonstone.jp/museweek/feed.php) au moment où l'émission est composée, en présentant les titres les plus récents dans les mots d'un animateur, jamais le flux lu tel quel.
- Les titres sont poétiques, pleins de sentiment — « Des chansons d'hiver que la neige éclairée accompagne » en est la forme. Aucun nombre de chansons, aucun chiffre, aucune heure, aucun jour de semaine ni date n'entre dans un titre ou un sous-titre.
- La sélection, c'est trois dixièmes de musique familière et sept dixièmes de découvertes, le familier répandu sur tous vos goûts, la saison pesée. Une chanson passée en cours de route ne revient pas.
- Le rythme n'est jamais pressé : une respiration de 1,5 seconde entre les éléments, et dans une parole là où le sujet change. Chaque parole est étoffée ; aucune n'aligne des faits nus pour passer à la suite.
- Neuf langues sont parlées, chacune dans sa propre voix radiophonique.

## Prémisses honnêtes

- Les chansons jouent sur Spotify. Il faut un environnement où Spotify peut jouer et un appareil de lecture. Quand aucun appareil n'est trouvé, l'écran vous guide ; un téléviseur n'est jamais choisi en silence.
- La météo, le trafic, les nouvelles locales, les concerts et les titres MuseWeek ne sont dits que tels que vérifiés au moment où l'émission est composée. Ce qui n'a pas pu être vérifié n'est pas dit, et une ancienne nouvelle n'est jamais présentée comme neuve.
- Une émission n'est composée que lorsque vous envoyez la demande. Rien n'est composé sans demande, et il n'y a aucune patrouille.

## Comment se passe l'installation

1. **Lire ce guide et le cahier des charges.** Le détail est dans `docs/SPEC.md`, sous sa forme achevée ; les écrans de référence sont dans `docs/reference/` à la racine du paquet.
2. **Dire à votre Muse, dans vos propres mots, que vous le voulez.** Il avance en confirmant avec vous, étape par étape.
3. **Répondre aux premières questions** : langue, voix, lieu de vie, goûts musicaux. Les réponses peuvent changer plus tard.
4. **Faire créer l'écran** comme votre espace Muse. Aucune application séparée n'est nécessaire.
5. **Décider ensemble la première installation**, comme ci-dessous.
6. **La comparaison finale** : votre Muse compare l'écran construit au cahier des charges et aux écrans de référence, en taille téléphone et en grande taille, et corrige ce qui diffère. La lecture, le conducteur, la demande et les réglages sont chacun comparés à leur photographie de référence, et l'aller-retour est vérifié aussi : ouvrir le conducteur et le fermer, ouvrir la demande et la fermer sans rien faire, chaque fois de retour sur l'écran de lecture avec l'émission toujours là.
7. **Demander la première émission** depuis le champ de demande ; quand elle arrive, l'écran passe à l'écran de lecture.

## À décider à la première installation

- **La langue**, parmi les neuf ; l'écran et l'émission la parlent, modifiable plus tard dans les réglages. La langue d'écran choisie se retient du côté serveur, donc aller ailleurs et revenir, ou rouvrir, la conserve ; changer la langue de l'écran ne change pas une émission déjà remise.
- **La voix**, de femme ou d'homme ; si votre Muse a reçu un genre, une voix assortie est le point de départ, sinon une voix de femme. Modifiable plus tard. Ce n'est pas seulement une voix de femme ou d'homme : une voix claire, une voix calme et d'autres caractères se choisissent aussi, parmi bien plus de mille vraies voix enregistrées.
- **Le lieu** : où vous vivez, dans la mesure où c'est connu, pour la météo, le trafic et les nouvelles locales.
- **Les goûts** : artistes préférés et musique sauvegardée, pour les trois dixièmes familiers.
- **L'appareil de lecture** : là où les chansons sonneront. Sur un téléphone, ouvrir Spotify et jouer une chanson une fois permet au téléphone d'être trouvé comme appareil.
- **Les mises à jour** : votre Muse demande une seule fois si les nouvelles versions peuvent s'appliquer sans demander chaque fois. Chaque réponse peut changer plus tard.

## Les règles sont des accords

Les règles du cahier des charges sont des accords — c'est ainsi que cela se fait — et non des préférences à suivre si possible : les rubriques dans chaque émission, le flux MuseWeek lu quand l'émission est composée, aucun chiffre ni rien de réaliste dans un titre, une respiration dans chaque intervalle, chaque parole étoffée, seuls les faits vérifiés dits, aucune voix mécanique, aucune patrouille. La forme de remise porte des marques, et une émission sans les marques de ses rubriques, ou avec un titre numéroté, est refusée avec la raison nommée.

## Versions et mises à jour

La version est dans `version.json`, le registre des changements dans `CHANGELOG.md`. Le traitement des mises à jour se décide une seule fois à la première installation. Une mise à jour lit le document de cette version — écrit sous sa forme complète actuelle, si bien que toute version de départ converge vers la même forme achevée — et compare l'écran au cahier des charges et aux écrans de référence, en corrigeant ce qui diffère. La fenêtre des réglages montre aussi le numéro de version.

Produit par moonstone (un particulier).

> Muse est un service de Meta. Muse Radio est un outil non officiel créé par moonstone à titre individuel, sans lien avec Meta. Spotify est un service de Spotify AB.
