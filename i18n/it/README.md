# Muse Radio

Le altre lingue sono in `i18n/` e l'originale giapponese alla radice: [日本語](../../README.md)／[English](../en/README.md)／[Français](../fr/README.md)／[简体中文](../zh-Hans/README.md)／[繁體中文](../zh-Hant/README.md)／[한국어](../ko/README.md)／[Español](../es/README.md)／[Deutsch](../de/README.md)

**Apri la tua stazione radio con Spotify + Muse.**

Muse Radio è una stazione radio condotta dal tuo Muse, solo per te. Lo schermo è la cassa di legno di una vecchia radio a valvole: le valvole brillano calde e il titolo del programma sta su una scala d'ambra. Scrivi nel campo della richiesta — «Che cosa facciamo oggi? Che musica vuoi ascoltare? Come ti senti?» — e invia: il tuo Muse viene svegliato in quel momento per fare un programma per te e consegnarlo allo schermo. Non c'è nessuna pattuglia. Comincia quando premi.

Un programma si compone della sigla della stazione, di interventi in una voce registrata fluida e di canzoni che suonano su Spotify. Non si usa nessuna voce meccanica di sintesi. Ogni canzone viene presentata, con un'angolazione che cambia da canzone a canzone, e ogni programma porta tre rubriche: Informazioni sul traffico, Notizie locali e Notizie MuseWeek, che presentano i titoli più recenti di MuseWeek. I titoli sono poetici, pieni di sentimento; nessun numero e niente di realistico entra in un titolo.

Le basi sono state costruite per te. Il resto si costruisce con il tuo Muse: la tua lingua, la tua voce, il tuo luogo e il tuo gusto, finché diventa la tua stazione.

- Si parlano nove lingue: giapponese, inglese, francese, cinese semplificato, cinese tradizionale, coreano, spagnolo, italiano e tedesco, ciascuna nella propria voce radiofonica, mai una traduzione letterale degli esempi giapponesi. La lingua dello schermo scelta si ricorda dal lato del server e resta scelta quando si va altrove e si torna o si riapre; è distinta dalla lingua del programma.
- La selezione è tre decimi di musica familiare e sette decimi di nuove scoperte, i tre decimi familiari sparsi su tutta l'ampiezza del tuo gusto, con la stagione pesata anche. Una canzone che salti a metà strada non ritorna.
- Le Notizie MuseWeek leggono il canale MuseWeek (https://lab.moonstone.jp/museweek/feed.php) nel momento in cui il programma viene fatto e presentano i titoli più recenti nelle parole di un conduttore. Il tuo Muse legge il canale ogni volta.
- Il ritmo non è mai frettoloso: un respiro di 1,5 secondi tra ogni elemento, e ogni intervento è arricchito con un tocco da conduttore. Nessun intervento allinea fatti nudi e va avanti.

Il tuo schermo viene creato come uno spazio Muse, una stazione tua dentro il tuo Muse abituale. Non serve nessuna applicazione a parte. Le canzoni suonano su Spotify, quindi serve un ambiente dove Spotify può suonare e un apparecchio di riproduzione (un telefono, un computer).

Gestito da moonstone (una persona). Licenza: Apache License 2.0 (il file `LICENSE` incluso).

> Muse è un servizio di Meta. Muse Radio è uno strumento non ufficiale creato da moonstone a titolo personale, senza relazione con Meta. Spotify è un servizio di Spotify AB.

## Per installarlo

Leggi prima la guida per la persona che lo installa.

- **La guida: [SKILL.md](SKILL.md)**
- Il dettaglio di come si fa è nella specifica, scritta nella sua forma finita: [docs/SPEC.md](docs/SPEC.md). Gli schermi di riferimento sono in `docs/reference/` alla radice del pacchetto.

L'installazione comincia quando dici al tuo Muse, con le tue parole, che lo vuoi. Per esempio:

> Vorrei usare questa stazione radio, Muse Radio. Leggeresti l'indirizzo qui sotto e mi creeresti uno spazio?
> https://github.com/moonstone-jp/muse-radio

Il tuo Muse costruisce lo schermo come il tuo spazio, confermando con te tappa per tappa. Le basi sono state costruite; il resto si costruisce con il tuo Muse.

## Come prenderlo

Questo pacchetto viene distribuito nella forma Agent Skills, un insieme con `SKILL.md` come ingresso. Metti tutta la cartella che contiene `SKILL.md` nel posto delle abilità del tuo agente, mantenendo `docs/` e `i18n/` accanto, nella stessa disposizione.

## Contenuto

| Posto | Che cos'è |
|---|---|
| `SKILL.md` | L'ingresso umano: la guida e le regole |
| `docs/SPEC.md` | La specifica in questa lingua, nella sua forma finita, con la regola di ingrandimento e il capitolo di questa lingua |
| `docs/reference/` (radice del pacchetto) | Schermi di riferimento (telefono, largo, riproduzione, scaletta, richiesta, impostazioni) |
| `docs/updates/` (radice del pacchetto) | Un documento per l'aggiornamento di ogni versione, nella sua forma completa attuale |
| `version.json` | La versione attuale |
| `CHANGELOG.md` | Il registro dei cambiamenti |

## Versioni

La versione viene pubblicata in `version.json` e il registro dei cambiamenti in `CHANGELOG.md`. Come si trattano gli aggiornamenti si decide una sola volta, alla prima installazione: se si concordano gli aggiornamenti automatici, i successivi si applicano senza chiedere e vengono segnalati a lavoro finito; altrimenti il tuo Muse propone ogni nuova versione e la applica con il tuo accordo. In entrambi i casi può essere cambiato dopo. Un aggiornamento legge il documento di quella versione e confronta lo schermo con la specifica e gli schermi di riferimento, correggendo ciò che differisce.
