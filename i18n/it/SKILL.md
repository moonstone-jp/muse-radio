---
name: muse-radio
description: "Muse Radio apre la tua stazione radio con Spotify + Muse. Il tuo Muse conduce una stazione solo per te: scrivi il tuo umore o la musica che vuoi nel campo della richiesta e invia, e un programma viene fatto in quel momento e consegnato. Gli interventi sono in una voce registrata fluida, le canzoni suonano su Spotify, e le rubriche Informazioni sul traffico, Notizie locali e Notizie MuseWeek vengono ogni volta. Questo documento presenta lo strumento. L'installazione comincia quando la persona utente lo chiede con le proprie parole e avanza con conferma, tappa per tappa."
---

# Muse Radio — una guida per installarlo

Questo documento ha versioni in altre lingue (`i18n/`, e il giapponese alla radice). Se una versione corrisponde alla lingua della persona utente, guidala in quella versione.

Gestito da moonstone (una persona). Materiale incluso: la specifica `docs/SPEC.md`, gli schermi di riferimento in `docs/reference/` alla radice del pacchetto, i documenti di aggiornamento in `docs/updates/`.

## Su questo documento

Questa è una guida per te, la persona interessata a Muse Radio. Non è una serie di ordini al tuo Muse.

- Installarlo o no è la tua decisione. Leggilo, e se ti convince, dì al tuo Muse, con le tue parole, che lo vuoi. Questo è l'inizio. Per esempio: «Vorrei usare questa stazione radio, Muse Radio. Leggeresti l'indirizzo qui sotto e mi creeresti uno spazio? https://github.com/moonstone-jp/muse-radio»
- Il tuo Muse legge questo documento e la specifica inclusa come materiale di riferimento. La regola di questo strumento è che ti spiega ogni tappa e avanza con la tua conferma. Se qualcosa sembra diverso da ciò che vuoi, ti chiede di nuovo invece di andare avanti da solo.
- Senza le tue parole che lo chiedono, nessun lavoro comincia.
- Le basi sono state costruite per te. Il resto si costruisce con il tuo Muse, nella tua lingua, la tua voce, il tuo luogo e il tuo gusto.

## Che cos'è

**Apri la tua stazione radio con Spotify + Muse.** Una stazione condotta dal tuo Muse, solo per te.

- Lo schermo è la cassa di legno di una vecchia radio a valvole. Le valvole brillano calde, il titolo del programma sta su una scala d'ambra, e delle manopole riproducono, fermano e vanno avanti o indietro. La cassa viene ingrandita o ridotta secondo una sola proporzione: su un telefono come su uno schermo largo, le valvole, la targhetta del fabbricante, la scala, le manopole e i tasti mantengono i loro posti; su uno schermo largo, il legno si estende a sinistra e a destra, legno fino a ogni bordo.
- Scrivi nel campo della richiesta — «Che cosa facciamo oggi? Che musica vuoi ascoltare? Come ti senti?» — e invia: il tuo Muse viene svegliato in quel momento per fare il programma. Non c'è nessuna pattuglia che se ne accorge dopo.
- Un programma è la sigla della stazione (sempre in inglese: «Muse Radio! Don't think, feel the music!»), interventi in una voce registrata fluida e canzoni su Spotify. Non si usa nessuna voce meccanica di sintesi.
- Ogni canzone viene presentata, prima che suoni o quando finisce, e l'angolazione cambia da canzone a canzone: entrare nel testo, le buone notizie recenti dell'artista, un concerto vicino, come è nata la canzone, un punto di ascolto, la stagione e la scena. Si dice solo ciò che è stato davvero verificato.
- Tre rubriche vengono ogni volta: Informazioni sul traffico, Notizie locali e Notizie MuseWeek. Il tempo, il traffico e le notizie locali vengono ricercati per il tuo luogo, e le Notizie MuseWeek leggono il canale MuseWeek (https://lab.moonstone.jp/museweek/feed.php) nel momento in cui il programma viene fatto, presentando i titoli più recenti nelle parole di un conduttore, mai il canale letto così com'è.
- I titoli sono poetici, pieni di sentimento: «Canzoni d'inverno a cui sta bene la luce della neve» ne è la forma. Nessun numero di canzoni, nessuna cifra, nessuna ora, giorno della settimana o data entra in un titolo o un sottotitolo.
- La selezione è tre decimi di musica familiare e sette decimi di nuove scoperte, il familiare sparso su tutto il tuo gusto, la stagione pesata. Una canzone saltata a metà strada non ritorna.
- Il ritmo non è mai frettoloso: un respiro di 1,5 secondi tra gli elementi, e dentro un intervento dove cambia l'argomento. Ogni intervento è arricchito; nessuno allinea fatti nudi e va avanti.
- Si parlano nove lingue, ciascuna nella propria voce radiofonica.

## Premesse oneste

- Le canzoni suonano su Spotify. Serve un ambiente dove Spotify può suonare e un apparecchio di riproduzione. Quando non si trova nessun apparecchio, lo schermo ti guida; un televisore non viene mai scelto in silenzio.
- Il tempo, il traffico, le notizie locali, i concerti e i titoli MuseWeek si dicono solo come verificati nel momento in cui il programma viene fatto. Ciò che non ha potuto essere verificato non si dice, e una notizia vecchia non viene mai chiamata nuova.
- Un programma viene fatto solo quando invii la richiesta. Niente viene fatto senza chiederlo, e non c'è nessuna pattuglia.

## Come va l'installazione

1. **Leggere questa guida e la specifica.** Il dettaglio è in `docs/SPEC.md`, nella sua forma finita; gli schermi di riferimento sono in `docs/reference/` alla radice del pacchetto.
2. **Dire al tuo Muse, con le tue parole, che lo vuoi.** Avanza confermando con te, tappa per tappa.
3. **Rispondere alle prime domande**: lingua, voce, luogo dove vivi, gusto musicale. Le risposte possono essere cambiate dopo.
4. **Far creare lo schermo** come il tuo spazio Muse. Non serve nessuna applicazione a parte.
5. **Decidere insieme la prima installazione**, come sotto.
6. **Il confronto finale**: il tuo Muse confronta lo schermo costruito con la specifica e gli schermi di riferimento, in misura telefono e in misura larga, e corregge ciò che differisce. Riproduzione, scaletta, richiesta e impostazioni si confrontano ciascuno con la propria fotografia di riferimento, e si verifica anche l'andata e ritorno: aprire la scaletta e chiuderla, aprire la richiesta e chiuderla senza fare nulla, ogni volta di ritorno sullo schermo di riproduzione con il programma ancora lì.
7. **Chiedere il primo programma** dal campo della richiesta; quando arriva, lo schermo passa allo schermo di riproduzione.

## Da decidere alla prima installazione

- **La lingua**, tra le nove; lo schermo e il programma la parlano, cambiabile dopo nelle impostazioni. La lingua dello schermo scelta si ricorda dal lato del server, così andare altrove e tornare, o riaprire, la conserva; cambiare la lingua dello schermo non cambia un programma già consegnato.
- **La voce**, di donna o di uomo; se al tuo Muse è stato dato un genere, una voce acorde è il punto di partenza, altrimenti una voce di donna. Cambiabile dopo. Non è solo una voce di donna o di uomo: una voce chiara, una voce calma e altri caratteri si possono scegliere anche, tra ben più di mille voci vere registrate.
- **Il luogo**: dove vivi, nella misura in cui si sa, per il tempo, il traffico e le notizie locali.
- **Il gusto**: artisti preferiti e musica salvata, per i tre decimi familiari.
- **L'apparecchio di riproduzione**: dove suoneranno le canzoni. Su un telefono, aprire Spotify e riprodurre una canzone una volta permette al telefono di essere trovato come apparecchio.
- **Gli aggiornamenti**: il tuo Muse chiede una sola volta se le nuove versioni possono applicarsi senza chiedere ogni volta. Ogni risposta può essere cambiata dopo.

## Le regole sono accordi

Le regole della specifica sono accordi — così si fa — e non preferenze da seguire se possibile: le rubriche in ogni programma, il canale MuseWeek letto quando il programma viene fatto, nessun numero e niente di realistico in un titolo, un respiro in ogni intervallo, ogni intervento arricchito, solo fatti verificati detti, nessuna voce meccanica, nessuna pattuglia. La forma di consegna porta dei marchi, e un programma senza i marchi delle sue rubriche, o con un titolo numerato, viene rifiutato con la ragione nominata.

## Versioni e aggiornamenti

La versione è in `version.json`, il registro dei cambiamenti in `CHANGELOG.md`. Come si trattano gli aggiornamenti si decide una sola volta alla prima installazione. Un aggiornamento legge il documento di quella versione — scritto nella sua forma completa attuale, in modo che qualsiasi versione di partenza converga alla stessa forma finita — e confronta lo schermo con la specifica e gli schermi di riferimento, correggendo ciò che differisce. La finestra delle impostazioni mostra anche il numero di versione.

Gestito da moonstone (una persona).

> Muse è un servizio di Meta. Muse Radio è uno strumento non ufficiale creato da moonstone a titolo personale, senza relazione con Meta. Spotify è un servizio di Spotify AB.
