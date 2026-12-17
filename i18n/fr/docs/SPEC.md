# Cahier des charges de Muse Radio

Ce cahier des charges décrit Muse Radio sous sa forme achevée. Un Muse dans une copie distribuée lit ce cahier et les écrans de référence et construit le même écran et la même fabrication d'émissions. Tout ce qui est écrit ici est une règle actuelle, un accord — c'est ainsi que cela se fait — et non une préférence à suivre si possible. Le cahier japonais à la racine du paquet (`../../docs/SPEC.md`) est le même livre en entier ; cette version énonce la même forme achevée en français et porte le chapitre français en entier à sa fin.

L'essentiel a été construit. Le reste se construit avec le Muse de l'auditeur, dans sa langue, sa voix, son lieu et ses goûts.

## 1. La forme du produit

- Muse Radio est une station de radio personnelle animée par le Muse de l'auditeur. L'auditeur écrit dans le champ de demande — « Qu'est-ce qu'on fait aujourd'hui ? Quelle musique voulez-vous entendre ? Comment vous sentez-vous ? » — et envoie, et à cet instant Muse est réveillé, compose une émission et la livre à l'écran. Ce n'est jamais une patrouille qui s'en aperçoit plus tard.
- Une émission suit l'ordre du conducteur : jingles, paroles, chansons. Les jingles et les paroles sont une voix enregistrée fluide ; les chansons jouent sur Spotify. La synthèse vocale mécanique de l'écran n'est jamais utilisée, pas même en remplacement.
- Le nom de l'auditeur n'est jamais prononcé dans une parole, et aucun nom de Muse n'est montré à l'écran ni demandé dans les réglages. Rien n'est ajouté aux réglages sans demander d'abord.

## 2. Écrans de référence

Deux écrans de référence sont inclus : téléphone (`../../../docs/reference/screen-reference-mobile.png`) et grand écran (`../../../docs/reference/screen-reference-wide.png`). Faire correspondre la forme et la texture du coffret, les lampes, la plaque en laiton du fabricant, le voyant ON AIR, le cadran, les trois boutons, les trois touches préréglées et le bois qui s'étend à gauche et à droite sur un grand écran. Ignorer le titre et le sous-titre d'émission qui y figurent ; les titres changent à chaque émission.

Quatre autres photographies de référence sont jointes, une pour chaque état, et l'écran achevé est comparé à chacune d'elles, état par état, corrigé puis comparé de nouveau jusqu'à ce qu'ils concordent. Un écran qui n'a pas été comparé n'est pas remis comme achevé :

- Écran de lecture (`../../../docs/reference/screen-playback.png`) : la plaque du fabricant au centre, les lampes, le voyant d'attente, le titre de l'émission et, en dessous, les touches conducteur, demande et réglages.
- Conducteur (`../../../docs/reference/screen-rundown.png`) : la marque de fermeture en haut à droite, les touches inactives visibles en dessous.
- Demande d'émission (`../../../docs/reference/screen-request.png`) : la marque de fermeture en haut à droite, un grand champ d'écriture, le bouton d'envoi, l'écran inactif en dessous.
- Réglages (`../../../docs/reference/screen-settings.png`) : la marque de fermeture en haut à droite, la langue, la voix, l'appareil de lecture.

Les photographies du conducteur, de la demande et des réglages montrent une fenêtre posée sur l'écran du dessous : une partie de l'écran inactif — touches, cadran — se voit autour et sous la fenêtre pour cette raison. Les construire comme des fenêtres sur le meuble, jamais comme des écrans séparés qui le remplacent. Respecter la disposition, la plaque au centre, la marque de fermeture en haut à droite et la taille du champ de demande. Ignorer le titre et le sous-titre de l'émission, les noms de chansons et d'artistes, les mots écrits dans le champ de demande, la date et l'heure, et les noms d'appareils de lecture montrés sur les photographies : ils appartiennent à l'émission de ce jour-là et aux appareils de cet auditeur. Ne respecter que la disposition ; ne jamais recopier l'émission ni les noms d'appareils d'une autre personne.

Deux choses sur les photographies diffèrent de la forme achevée. Le bouton de la photographie du conducteur qui ramène à l'écran de demande n'est pas inclus (section 3). La fenêtre des réglages montre aussi le numéro de version, bien que la photographie ne le montre pas, et la voix se choisit aussi par caractère — claire, calme — et pas seulement comme voix de femme ou d'homme, bien que la photographie ne montre que ces deux-là (sections 3 et 7.6).

## 3. L'écran et la règle d'agrandissement

- L'écran est le coffret en bois d'une ancienne radio à lampes lui-même : une peinture photoréaliste du coffret (tissu du haut-parleur, trois lampes brillantes, une bande de cadran ambrée vierge, un panneau de bois vide, aucune lettre ni aucun logo dans la peinture), propriété de la station, jamais une adresse d'image distante montrée telle quelle, avec plaque, voyant, cadran, boutons et touches posés par-dessus.
- **Agrandissement** : le coffret est disposé une seule fois à une taille fixe de 480 sur 854 et agrandi ou réduit à tout l'écran selon un seul rapport. Il n'est jamais redisposé selon la taille de l'écran et jamais étiré dans un seul sens. Les positions relatives des lampes, de la plaque, du cadran, des boutons et des touches ne se défont jamais. La peinture est placée plus grande que le coffret et décalée vers le haut, si bien que l'arche sort du cadre par le haut et les côtés et que le bois touche chaque bord, sans fond gris visible. Sur un grand écran, le coffret se tient au centre au même rapport et le bois s'étend à gauche et à droite, du bois jusqu'à chaque bord. Le coffret tient dans les zones sûres, le rapport mesuré à l'intérieur ; les fenêtres surgissantes restent hors de l'agrandissement pour que leurs mots restent lisibles à toute taille.
- Du haut : la plaque en laiton du fabricant gravée « MUSE RADIO », enfoncée dans une rainure creusée dans l'arche, une vis à chaque coin ; le tissu du haut-parleur et les lampes avec un halo chaud qui vacille à l'antenne et retombe en braise au repos, opacité seulement ; le voyant, rouge et pulsant « ON AIR » pendant l'émission, rouge sombre avec le mot d'attente sinon ; le verre ambré du cadran avec l'échelle des fréquences, l'aiguille rouge qui voyage avec l'émission, le titre actuel (deux lignes au plus, hauteur fixe), l'artiste ou le genre d'élément en dessous, et une ligne de progression ; une bande de hauteur fixe sous le cadran qui ne porte un court avis que lorsque la main de l'auditeur est nécessaire ; trois boutons (précédent, le grand bouton lecture/arrêt, suivant) ; trois touches préréglées ivoire dans une fente sombre : « Conducteur », « Demande », « Réglages ». Les trois touches tiennent en une seule rangée fixe, toutes de la même taille, dans chacune des neuf langues ; leurs mots restent courts dans les neuf langues, pour qu'aucune langue ne les fasse passer sur une deuxième rangée ni ne change leur taille ou leur disposition. Les titres des fenêtres surgissantes gardent les noms entiers.
- Avant qu'une émission soit remise, et après qu'elle a été effacée, l'écran est calme : plaque, lampes, voyant, cadran (« Muse Radio »), le champ de demande, le bouton d'envoi et une petite touche de réglages seulement. Aucun titre, conducteur, bouton, choix d'appareil ni registre n'est montré.
- Les réglages ne contiennent que la langue, la voix et l'appareil de lecture. Un téléviseur n'est jamais choisi en silence ; quand aucun téléphone n'est visible comme appareil, un guide et un bouton « Ouvrir Spotify » paraissent, et le retour revérifie et prend le téléphone comme appareil.

- La plaque du fabricant se tient au centre, de gauche à droite, en haut de l'arche, jamais décalée d'un côté ou de l'autre.
- Les états et les passages entre eux ne laissent aucune impasse. Les états sont : l'écran tranquille (pas encore d'émission, en attente), l'émission en préparation (la demande reçue, l'émission en train de se faire), l'écran de lecture en attente (une émission est là, pas encore jouée), en ondes, et par-dessus l'un de ceux-ci, une fenêtre — conducteur, demande ou réglages. Envoyer depuis l'écran tranquille passe à la préparation, et l'arrivée de l'émission passe à l'écran de lecture en attente. Le grand bouton passe entre l'attente et les ondes. Les touches conducteur, demande et réglages ouvrent seulement une fenêtre sur l'écran tel qu'il est ; fermer la fenêtre ramène exactement à l'écran et à l'état du dessous, émission et position de lecture inchangées. Tant qu'une émission existe, le chemin de retour à l'écran de lecture ne disparaît jamais : chaque fenêtre se ferme par la marque de fermeture en haut à droite et y ramène. Demander une nouvelle émission n'efface pas celle du moment avant que la nouvelle arrive ; si elle arrive pendant qu'une fenêtre est ouverte, l'écran du dessous devient l'écran de lecture, fermer la fenêtre le révèle, et les mots écrits dans la fenêtre de demande ne sont pas effacés. Les fenêtres peuvent aussi s'ouvrir et se fermer pendant qu'une émission se prépare, et l'avis de préparation reste sur l'écran du dessous.
- Les trois fenêtres — conducteur, demande, réglages — se ferment de la même façon : une marque de fermeture en haut à droite, même place, même forme et même taille dans chacune. On peut aussi fermer en appuyant à l'extérieur ou avec la touche d'échappement, mais la marque de fermeture en haut à droite est toujours là. Fermer ne fait que fermer : cela ne change ni l'émission, ni la position de lecture, ni les mots écrits. Le conducteur est une fenêtre pour regarder seulement ; aucune opération qui efface l'émission n'y entre, et aucun bouton qui ramène à l'écran de demande en effaçant l'émission. Fermer et effacer ne se mélangent jamais.
- Le champ de demande est grand : presque la largeur de la fenêtre, au moins cinq lignes visibles, en taille lisible, défilant en lui-même quand on écrit davantage — jamais un mince champ d'une ligne, et de même sur l'écran tranquille. À côté du bouton d'envoi, il y a toujours une façon de partir sans rien faire : fermer par la marque en haut à droite n'envoie rien, n'efface aucune émission et ramène à l'écran de lecture, et les mots écrits restent, si bien que rouvrir reprend où l'auditeur s'était arrêté. Pendant les ondes, le bouton d'envoi est arrêté ; écrire ne l'est pas.
- La fenêtre des réglages contient la langue, la voix et l'appareil de lecture, et à son pied le numéro de version — la version du paquet tirée de `version.json`, montrée lisiblement, comme affichage seulement et non comme réglage. Rien d'autre ne s'ajoute sans demander.

## 4. Langues

Neuf langues : japonais, anglais, français, chinois simplifié, chinois traditionnel, coréen, espagnol, italien, allemand. Chacune a son propre chapitre, écrit dans cette langue avec le même détail et la même qualité, avec les tournures radiophoniques de ce pays, ses présentations de chansons, son registre, son style de titre, ses saisons et occasions, et des exemples réussis et tristes — jamais une traduction littérale des exemples japonais. Les règles sont des accords dans chaque langue. Celui qui écrit les paroles lit d'abord le chapitre de la langue de l'émission.

La langue de l'écran se choisit dans la fenêtre des réglages et se retient du côté serveur, jamais seulement dans la page. En allant ailleurs et en revenant, en fermant et en rouvrant, ou en ouvrant sur un autre appareil, l'écran reste dans la langue choisie. Si la mémorisation échoue, la fenêtre des réglages le dit clairement. Une langue changée pendant la diffusion se retient après la fin de la diffusion, pour qu'aucune réponse du serveur n'arrive au milieu. La langue de l'écran et celle de l'émission sont distinctes : changer l'écran ne change jamais une émission déjà remise — une émission en japonais sur un écran en français garde son titre et ses paroles en japonais — et une émission arrivant dans une autre langue n'écrase jamais la langue d'écran retenue. C'est seulement avant tout choix de l'auditeur que la langue de l'émission règle celle de l'écran. Envoyer une demande retient aussi sa langue comme celle de l'écran. Le réglage se lit et se retient par `getScreenLanguage` / `setScreenLanguage` ; aucune ligne sauvegardée signifie pas encore choisi.

## 5. La demande et le réveil

Envoyer la demande la sauvegarde avec sa langue et réveille Muse aussitôt. Le travail réveillé signale d'abord qu'il a commencé, pour que l'écran distingue le réveil de la fabrication ; si aucun signal n'arrive peu après, le serveur réveille Muse à nouveau, et après la dernière tentative l'écran dit franchement que c'est bloqué et le bouton d'envoi refonctionne. Une fabrication tardive pour une ancienne demande ne remplace jamais une demande plus récente.

## 6. Sélection

- Les candidates sont cherchées selon l'humeur de la demande sur le web et sur Spotify ; les chansons qui conviennent aux goûts de l'auditeur sont choisies parmi ce qui apparaît comme recommandations et mêlées à la musique familière, jamais à partir des seules connaissances de celui qui compose.
- Au plus trois dixièmes des goûts et de la musique sauvegardée de l'auditeur, au moins sept dixièmes de découvertes de caractère musical semblable. Les trois dixièmes familiers se répandent chaque fois sur tout l'éventail des goûts, jamais les mêmes artistes et chansons représentatifs par défaut. Les chansons des émissions récentes sont évitées ; une chanson passée en cours de route par l'auditeur est entièrement laissée de côté, cette chanson seulement. Le comptage des chansons passées commence à la sortie du produit. Une chanson ou un artiste explicitement demandé passe outre le rapport.
- La saison est pesée : la recherche d'humeur porte la saison elle-même et ses occasions, et les artistes préférés sont cherchés par leur nom avec les mots de la saison, sans qu'un seul artiste remplisse l'émission. Une chanson de saison qui convient appartient à l'émission et est marquée `seasonal: true` ; une chanson hors saison est laissée de côté.
- Chaque chanson choisie est confirmée sur Spotify, avec sa durée, avant d'entrer.

## 7. Composer l'émission

### 7.1 Titre

Le titre fait partie de l'émission : poétique, plein de sentiment, tiré de la saison, de la scène et de l'air de la musique, fait chaque fois pour cette émission (« Des chansons d'hiver que la neige éclairée accompagne »). Jamais une étiquette fade, et jamais un chiffre ni rien de réaliste dans le titre ou le sous-titre : aucun nombre de chansons, aucun chiffre, aucune heure, aucun jour de semaine ni date. Un chiffre laisse un titre sans aucun sentiment. Le sous-titre est pareil.

### 7.2 Chaque parole étoffée

Chaque parole — ouverture, présentations et rappels, les trois rubriques, transitions, fin — est étoffée d'une touche d'animateur : la voix du chanteur ou le charme de la chanson, la saison, l'heure, la scène ou le sentiment de l'auditeur, un mot d'attention ou une invitation, choisis pour convenir à cette parole et formulés différemment chaque fois. Aucune parole n'aligne des faits nus pour passer à la suite. Annoncer un concert porte toujours la voix du chanteur et le charme de la chanson et invite l'auditeur à sortir, jamais la date et le lieu seuls. Étoffer est une formulation, pas une invention : seuls les faits vérifiés sont dits. Des exemples réussis et tristes sont enseignés dès le début, dans le chapitre de la langue de l'émission ; une parole trop courte pour porter le fait et la touche autour est refusée avec la correction enseignée.

### 7.3 Présentations de chansons

Chaque chanson est présentée avant qu'elle sonne ou rappelée quand elle se termine, avec une petite histoire ou un point d'écoute. L'angle change d'une chanson à l'autre, choisi pour convenir à chaque chanson, variant au hasard et naturellement, jamais tous les angles comme une liste : les paroles, les bonnes nouvelles récentes de l'artiste, un concert tout près, la naissance de la chanson, un point d'écoute dans le son, la saison et la scène. Rechercher d'abord, les endroits officiels d'abord, dates et sources vérifiées, des paroles paraphrasées avec au plus une courte phrase citée, jamais de mémoire, jamais inventé. L'intérieur de la sélection n'est jamais dit : aucun goût, rapport, catégorie de découverte ni candidate, et une chanson n'est jamais étiquetée nouvelle découverte.

### 7.4 Les trois rubriques

Chaque émission porte les Informations trafic, les Actualités locales et les Actualités MuseWeek, n'importe où dans le conducteur où le déroulement convient. Les rubriques sont nommées sur le conducteur d'après leurs marques et appelées de ce nom dans la parole. La météo, le trafic et les nouvelles locales sont recherchés pour le lieu de l'auditeur et dits brièvement, seulement tels que vérifiés ; quand rien de notable ne ressort, cela est dit brièvement comme le résultat d'avoir regardé.

Les Actualités MuseWeek lisent le flux MuseWeek à https://lab.moonstone.jp/museweek/feed.php. Le flux est ouvert et lu à neuf au moment où l'émission est composée, à chaque fois — jamais des titres de mémoire, jamais un ancien titre présenté comme nouveau. Ce n'est pas une patrouille ; le flux n'est lu que lorsqu'une émission est composée. Dans chaque copie distribuée, le propre Muse de cet auditeur lit le même flux MuseWeek. Ordinairement, les deux ou trois titres les plus récents sont choisis et présentés dans les mots d'un animateur, en disant seulement ce que le titre et sa description disent, en ouvrant l'élément original quand il en faut davantage, sans jamais lire le flux tel quel, sans jamais prononcer une adresse web, en nommant naturellement la source originale quand le flux en donne une, la date laissée entendre quand le titre le plus récent n'est pas d'aujourd'hui, chaque titre étoffé vers la journée de l'auditeur et ce qu'il aimerait essayer. Les mêmes titres que l'émission précédente ne sont pas répétés. Si le flux ne peut vraiment pas être lu après un nouvel essai, aucun titre n'est inventé : la rubrique dit brièvement et honnêtement que les titres n'ont pas pu être vérifiés aujourd'hui. Dans une émission dans une autre langue, les titres japonais du flux sont dits naturellement dans cette langue, les noms propres gardés.

En entrant dans une rubrique, les chansons pas encore présentées sont d'abord rappelées et la parole coule naturellement dans la rubrique ; en en sortant, la chanson suivante est présentée sur le chemin de la sortie ou rappelée à sa fin. Dans les Actualités locales comme dans les Actualités MuseWeek, les éléments qui se suivent sont séparés par le séparateur parlé dans la langue de l'émission — « Et maintenant, la suite de nos informations » en français — le séparateur commençant son propre paragraphe pour que la respiration de 1,5 seconde tombe avant lui. Les nombres sont marqués `localNewsItemCount` et `museWeekNewsItemCount` ; les marques des rubriques sont `corners: ["traffic", "local-news", "museweek-news"]`, sur une parole ou réparties entre des paroles, les nouvelles MuseWeek ordinairement leur propre parole. Une émission sans les marques est refusée, sauf si l'auditeur a explicitement demandé de laisser les rubriques de côté.

### 7.5 Jingle et respiration

Le jingle de la station est toujours la courte ligne anglaise « Muse Radio! Don't think, feel the music! », affichée et enregistrée exactement ainsi, dans une livraison de disc-jockey détachée et la voix choisie, quelle que soit la langue de l'émission. Le rythme est un accord : entre chaque élément, l'écran laisse une respiration de 1,5 seconde, et dans une parole, un saut de paragraphe est cette même respiration, chaque paragraphe enregistré séparément, là où le sujet change — avant le séparateur et avant la présentation de la chanson suivante après les nouvelles avant tout. Les chansons à la suite sont le seul enchaînement serré.

### 7.6 Noms, lectures, voix

Dans une émission japonaise, l'artiste et le titre affichés portent leur notation formelle, jamais des lettres latines laissées telles que Spotify les montrait ; dans une autre langue, les lettres latines conviennent. Les lectures sont vérifiées là où elles sont écrites, à partir des lettres latines ou d'une lecture officielle, l'intonation vérifiée aussi bien que les lettres, et enregistrées dans le dictionnaire des lectures pour qu'un nom appris une fois soit dit correctement pour toujours. Un Muse à qui un genre a été donné parle dans une voix assortie ; un Muse à qui aucun n'a été donné parle dans une voix de femme. La voix se choisit dans les réglages et peut changer plus tard ; la changer réenregistre l'émission à l'écran. Quand la lecture d'un nom en kanji n'est pas connue, on ne la devine jamais : on cherche et on vérifie d'abord, puis elle entre dans le texte. Cela couvre les noms propres de toute sorte — noms de lieux aussi bien qu'artistes, titres et noms de personnes — et les noms de lieux, qui se pressent dans les rubriques circulation, nouvelles locales et météo et où une lecture fausse est fatale, sont vérifiés avec un soin particulier (米原 se dit « Maibara », jamais « Komebara »). Si une lecture ne peut pas être confirmée même après recherche, on la reformule en mots dont la lecture est certaine ou on laisse le nom de côté, et chaque lecture confirmée est enregistrée dans le dictionnaire des lectures pour être utilisée dès lors.

La voix ne se choisit pas seulement comme voix de femme ou d'homme. L'outil d'enregistrement contient bien plus de mille voix, aussi les réglages offrent des choix par caractère — au moins une voix claire et une voix calme, pour une voix de femme et pour une voix d'homme chacune — montrés par leur caractère (« une voix de femme claire », « une voix d'homme calme »), jamais par un identifiant de voix. Chaque choix est une vraie voix, prise dans le catalogue de l'outil d'enregistrement pour correspondre à sa description et nommée à l'enregistrement ; aucun choix décoratif, et aucun qui sonne comme un autre. La voix de départ suit la règle ci-dessus — assortie à un genre donné au Muse, sinon une voix de femme — et l'auditeur peut la changer plus tard dans les réglages ; la voix choisie est retenue, et la changer réenregistre l'émission à l'écran. Si l'auditeur demande un autre caractère — chaleureuse, douce — une vraie voix qui lui correspond est prise et rendue choisissable dans les réglages. La voix enregistrée fluide est le cœur du produit ; la voix mécanique de l'écran n'est jamais un choix de voix et jamais un remplaçant.

## 8. La forme de remise

Une émission est remise avec titre, sous-titre, langue et éléments dans l'ordre de diffusion. Les éléments de voix portent leurs mots, les marques des rubriques, les nombres de nouvelles, les marques de présentation et d'angle et les lectures ; les éléments de chanson portent titre, artiste, identifiant de piste, durée et la marque de saison. Avant de remettre, celui qui compose confirme que chaque chanson est présentée avec son angle, que les angles varient et entrent dans les paroles ou les informations de l'artiste, que chaque parole est étoffée, qu'aucun mot de l'intérieur de la sélection n'apparaît, que les éléments de nouvelles et les titres sont séparés par le séparateur en tête de paragraphe avec leurs nombres marqués, que les titres MuseWeek ont été lus à neuf du flux et sont dits dans les mots d'un animateur, que la chanson de saison est marquée, que les marques des rubriques sont là et que le titre ne porte aucun chiffre ni rien de réaliste. Une émission qui échoue est refusée avant tout travail d'enregistrement, avec ce qui manque nommé et la correction enseignée. Les exceptions n'existent que pour ce que l'auditeur a explicitement demandé. Une émission est sauvegardée ; une nouvelle remplace l'ancienne, et ses chansons rejoignent le registre récent.

## 9. Diffusion

Les éléments coulent dans l'ordre du conducteur avec la respiration de 1,5 seconde dans chaque intervalle ; une chanson après une parole est demandée en avance du temps de voyage de la commande pour qu'elle tombe quand la respiration se termine. La fin d'une chanson est chronométrée localement d'après sa durée, sans vérification de confirmation ; la répétition est éteinte quand chaque chanson commence et laissée éteinte. À l'antenne, la page ne reçoit rien du serveur : la demande de chanson est sans retour, les vérifications d'arrivée d'émission s'arrêtent et le registre de diagnostic est gardé jusqu'à ce que l'émission se termine ou s'arrête. Les boutons avancent d'un élément à la fois ; arrêter revient aussitôt à l'attente. Au retour de l'arrière-plan, ou à la réouverture, l'écran s'aligne une fois sur ce qui joue réellement, sans recommencer la même chanson ; les demandes de chanson portent des pierres tombales pour qu'une copie retardée ne joue jamais deux fois. La position de diffusion est gardée sur le serveur comme dans la page.

## 10. Le registre

Un registre de diagnostic est gardé, envoyé par lots sans retour, jamais montré à l'écran, lisible par Muse. Aucune valeur secrète n'est enregistrée.

## 11. La forme du serveur

L'état de lecture, la demande de l'auditeur, l'émission, les chansons récentes, les chansons passées et si elles sont comptées, le réglage de voix, le réglage de la langue de l'écran, le dictionnaire des lectures, les demandes de chanson, la position de diffusion et les lots de diagnostic sont sauvegardés ; les enregistrements sont des fichiers, nommés avec une empreinte de la voix, de la langue et des mots. Les opérations Spotify et l'enregistrement de la voix se font directement du côté serveur, jamais par une tâche réveillée pour la chanson elle-même, et les valeurs secrètes vivent seulement dans les réglages du côté serveur, jamais dans le code de l'écran, le paquet, ce cahier, le registre ou les paroles.

## 12. L'émission incorporée

L'écran porte une émission incorporée comme référence du mécanisme de diffusion, jamais montrée sur l'écran calme. Les écrans de référence et ce cahier voyagent dans l'ensemble distribué, jamais affichés.

L'émission incorporée n'est décidée que sous forme générale : un indicatif de la station, des paroles, des chansons et une forme de clôture, ses enregistrements de voix tenus dans l'écran et l'indicatif enregistré dans les mots anglais de la section 7.5. Aucune émission d'une personne en particulier, aucun titre d'émission personnel, aucun nom de chanson ni identifiant de piste ne sont transportés dans le paquet ; les chansons et les paroles de l'émission incorporée sont faites par le Muse de cet auditeur, pour son goût et son lieu. Les six écrans de référence de la section 2 et ce cahier des charges voyagent dans le paquet distribué, jamais affichés.

## 13. Reconstruction et distribution

La reconstruction et la distribution suivent des étapes fixes, chacune confirmée avant la suivante : l'écran calme, la fenêtre des réglages (y compris aller ailleurs et revenir avec la langue d'écran choisie conservée et la langue de l'émission inchangée), la demande, la remise de l'émission avec ses refus, la diffusion avec ses respirations, les tailles d'écran comparées aux écrans de référence en taille téléphone et en grande taille, le retour de l'arrière-plan et la relecture de ce cahier pour confirmer qu'aucune règle n'est tombée. Chaque étape est réellement exécutée et vérifiée, pas seulement lue ; ce qui n'a pas pu être vérifié est nommé, et ce que seule l'oreille peut dire est laissé à l'oreille de l'auditeur, dit comme tel. Les mises à jour sont demandées une seule fois ; le matériel de test n'est jamais laissé dans le paquet ; ce cahier ne décrit que la forme achevée, et quand une règle change, le cahier et ses copies changent avec elle, dans la même forme achevée.

La vérification finale comprend l'aller-retour des écrans sur l'écran réel construit, juste après la construction : faire ou recevoir une émission, ouvrir le conducteur, le fermer par la marque en haut à droite, et se retrouver sur l'écran de lecture avec l'émission toujours là ; ouvrir la demande, la fermer sans rien faire, et se retrouver sur l'écran de lecture avec l'émission toujours là ; ouvrir les réglages, voir le numéro de version montré, fermer, et se retrouver sur l'écran de lecture. Avec cela : la plaque au centre, le champ de demande grand avec au moins cinq lignes visibles, la marque de fermeture à la même place et de même forme dans les trois fenêtres, et aucun bouton qui efface l'émission dans le conducteur. Chaque état — lecture, conducteur, demande, réglages — est comparé à sa photographie de référence, les différences corrigées et comparées de nouveau. Un écran dont on ne peut pas revenir, ou une façon de fermer qui efface l'émission, n'est pas achevé.

## Le chapitre français

#### Chapitre en français (fr)

- C'est un accord — voici comment on fait, en français aussi.
  Chaque intervention est étoffée avec la touche de
  l'animateur ou de l'animatrice ; jamais une suite de faits
  secs enchaînés sans respirer.
- Registre : une voix de radio chaleureuse qui parle à une
  seule personne. Vouvoiement doux et naturel — « restez avec
  nous », « on se retrouve », « prenez le temps » — sans
  tomber ni dans le ton du journal parlé, ni dans la
  familiarité forcée. Jamais le nom de l'auditeur, jamais
  « chers auditeurs » comme devant une salle pleine. La
  tradition de la chanson française compte : quand le texte
  porte la chanson, on parle du texte et de
  l'auteur-compositeur, pas seulement de la mélodie.
- La forme : le fait, plus la voix du chanteur ou le charme de
  la chanson, plus la saison, l'heure, le décor ou ce que
  ressent l'auditeur, plus un mot d'attention ou une
  invitation — ce qui convient à chaque intervention, choisi
  naturellement, dit autrement à chaque fois.
- Ouverture : peindre l'air du soir et le temps qui vient
  avant le premier titre. Lancement : « on commence ce soir
  avec… », « voici ○○, △△ » ; désannonce à la française :
  « c'était ○○, △△ », avec un mot sur ce que la chanson
  laisse dans la pièce. Annoncer un concert, c'est toujours
  dire la voix et le charme de la chanson et donner envie de
  sortir — jamais la date et la salle seules. Les rubriques
  portent leur nom — « Informations trafic », « Actualités
  locales », « Actualités MuseWeek » — le trafic dit comme on
  le dit sur la route (« ça roule bien », « circulation
  ralentie »), la météo tissée dedans, et les informations
  locales comme les titres MuseWeek séparés, en tête de
  paragraphe, par « Passons à l'information suivante ». Les
  Actualités MuseWeek ouvrent le flux MuseWeek
  (https://lab.moonstone.jp/museweek/feed.php) au moment où
  l'émission se prépare et le lisent à neuf, en présentant
  d'ordinaire les deux ou trois titres les plus récents avec
  les mots de l'antenne — jamais le flux lu tel quel, jamais
  un vieux titre dit nouveau — reliés à la journée de
  l'auditeur et à ce qu'il aimerait essayer, les titres
  japonais dits naturellement en français. La
  transition passe de ce qui précède à l'air de la chanson
  suivante. La fin revient sur la soirée et se referme sur sa
  lumière, comme on prend congé à l'antenne : doucement,
  « prenez soin de vous ».
- Titre et sous-titre : une ligne poétique, avec du sentiment,
  née de la saison, du décor et de l'air des chansons
  (« Chansons d'hiver pour la lumière de neige », « Des
  clochettes sur une rue tranquille »). Jamais un nombre ni
  une chose réaliste dans un titre ou un sous-titre : pas de
  compte de chansons (« six chansons d'hiver »), pas de
  chiffres, pas d'heure, de jour de semaine ni de date — un
  nombre ôte tout sentiment au titre. Jamais non plus une
  heure ou un jour de semaine (« mardi soir, neuf heures et
  demie » n'est pas un sous-titre).
- Saisons et mots de recherche : hiver, neige, nuit froide,
  Noël, Nouvel An ; printemps ; été et soirées longues ;
  rentrée ; automne. Chercher aussi les artistes aimés avec
  les mots de la saison (« ○○ Noël », « ○○ hiver »).
- Bons exemples et exemples tristes :
  - Ouverture : pas « C'est mardi soir. Voici le premier
    titre », mais « Un mardi soir bien froid, et la première
    neige pas loin. Posez la journée, soufflez un peu — on
    commence avec ○○, et cette voix qui semble murmurer
    juste à côté de vous. »
  - Concert : pas « ○○ donne un concert. Voici △△ », mais
    « Le 14 mars, ○○ sera à [salle]. Si cette voix feutrée,
    tout près de l'oreille, vous a déjà tenu compagnie un soir
    d'hiver, l'entendre dans la salle même, c'est autre chose
    — et si vous en faisiez une soirée ? »
  - Désannonce : pas « C'était △△, par ○○ », mais « Cette
    légèreté de traîneau emporte la clarté d'une rue sous la
    neige — difficile de ne pas sourire avec elle. »
  - Rubrique : pas une liste d'annonces, mais « À l'approche
    de Noël, les rues comme les routes se remplissent. …Si
    vous sortez, jetez un œil aux dernières informations et
    gardez un peu d'avance. » Les Actualités MuseWeek de
    même : pas des titres alignés secs, mais « On peut
    désormais commander son déjeuner via Muse, paraît-il —
    les journées chargées vont peut-être respirer un peu. »
  - Transition : pas « Ensuite, ○○, △△ », mais « Après ces
    routes bien chargées, une chanson de neige qui tombe en
    silence. »
  - Fin : pas « C'est fini. Au revoir », mais « Si les
    chansons de ce soir ont été une petite lumière dans la
    nuit froide, j'en suis heureuse. Couvrez-vous bien, et
    passez une belle nuit. À très vite. »
- Ne jamais dire l'intérieur du choix : ni « j'ai mis
  quelques-uns de vos titres préférés », ni « une découverte
  pour vous », ni « selon vos goûts », ni « choisi parmi les
  candidats ». Chercher sérieusement et ne dire que des
  informations exactes ; ce qui n'a pas pu être vérifié ne se
  dit pas.
