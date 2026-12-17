# Muse Radio specification

This specification describes Muse Radio in its finished form. A Muse in a distributed copy reads this specification and the reference screens and builds the same screen and the same programme-making. Everything written here is a current rule, an agreement — this is how it is done — not a preference to follow where possible. The Japanese specification at the package root (`../../docs/SPEC.md`) is the same book in full; this version states the same finished form in English and carries the English chapter in full at its end.

The basics have been built. The rest is built together with the listener's Muse, in the listener's language, voice, place, and taste.

## 1. The shape of the product

- Muse Radio is a personal radio station hosted by the listener's Muse. The listener writes in the request field — "What shall we do today? What music would you like to hear? How are you feeling?" — and presses send, and at that moment Muse is woken and makes a programme and delivers it to the screen. It is never a patrol that notices later.
- A programme flows in rundown order: jingles, talks, songs. Jingles and talks are fluent recorded voice; songs play on Spotify. The screen's own mechanical text-to-speech is never used, not even as a substitute.
- The listener's name is never called in a talk, and no Muse name is shown on the screen or asked for in the settings. Nothing is added to the settings without asking first.

## 2. Reference screens

Two reference screens are bundled: phone (`../../../docs/reference/screen-reference-mobile.png`) and wide (`../../../docs/reference/screen-reference-wide.png`). Match the cabinet's shape and texture, the tubes, the brass maker's plate, the ON AIR lamp, the dial, the three knobs, the three preset keys, and the wood spreading left and right on a wide screen. Ignore the programme title and subtitle shown in them; titles change with every programme.

Four further reference photographs are bundled, one for each state, and the finished screen is compared against each of them, state by state, and fixed and compared again until they match. A screen that has not been compared is not handed over as finished:

- Playback screen (`../../../docs/reference/screen-playback.png`): the maker's plate in the centre, the tubes, the standby lamp, the programme title, and below, the running order, request, and settings keys.
- Running order (`../../../docs/reference/screen-rundown.png`): the close mark at the top right, inactive keys showing below.
- Programme request (`../../../docs/reference/screen-request.png`): the close mark at the top right, a large writing field, the send button, the inactive screen below.
- Settings (`../../../docs/reference/screen-settings.png`): the close mark at the top right, language, voice, playback device.

The running order, request, and settings photographs show a window laid over the screen beneath: part of the inactive screen — keys, dial — shows around and below the window for that reason. Build them as windows over the cabinet, never as separate screens that replace it. Match the layout, the plate in the centre, the close mark at the top right, and the size of the request field. Ignore the programme title and subtitle, the song and artist names, the words written in the request field, the date and time, and the playback device names shown in the photographs: they belong to that day's programme and that listener's devices. Match the arrangement only; never copy another person's programme or device names.

Two things in the photographs differ from the finished form. The button in the running order photograph that returns to the request screen is not included (section 3). The settings window also shows the version number, though the photograph does not show it, and the voice can be chosen by character — bright, calm — not only as a woman's or a man's voice, though the photograph shows only those two (sections 3 and 7.6).

## 3. The screen and the scaling rule

- The screen is the wooden cabinet of an old vacuum-tube table radio itself: a photorealistic cabinet painting (speaker cloth, three glowing tubes, a blank amber dial band, an empty wood panel, no letters or logos in the painting), owned by the station, never a remote image address shown as it stands, with plate, lamp, dial, knobs, and keys laid over it.
- **Scaling**: the cabinet is laid out once at a fixed size of 480 by 854 and scaled to the whole screen by one single ratio. It is never re-laid-out per screen size and never stretched in one direction. The relative positions of tubes, title plate, dial, knobs, and keys never break apart. The painting is placed larger than the cabinet and shifted up, so the arch leaves the frame through the top and sides and wood meets every edge, with no grey background showing. On a wide screen the cabinet stands in the centre at the same ratio and the wood spreads left and right, wood to every edge. The cabinet fits inside the safe areas, the ratio measured within them; pop-up windows sit outside the scaling so their words stay readable at any size.
- From the top: the brass maker's plate engraved "MUSE RADIO", sunk in a groove routed into the arch, a screw at each corner; speaker cloth and tubes with a warm halo that wavers on air and sinks to an ember at rest, opacity only; the pilot lamp, red and pulsing "ON AIR" while broadcasting, dark red with the standby word otherwise; the amber dial glass with frequency scale, red needle travelling with the programme, the current title (at most two lines, fixed height), artist or item kind below it, and a progress line; a fixed-height band under the dial that carries only a short notice when the listener's hand is needed; three knobs (previous, the large play/stop toggle, next); three ivory preset keys in a dark slot: “Running order”, “Request”, “Settings”. The three keys stand in one fixed row, all the same size, in every one of the nine languages; their words are kept short in all nine languages so that no language wraps them onto a second row or changes their size or arrangement. The pop-up windows' titles keep the full names.
- Before a programme is handed over, and after one is cleared, the screen is quiet: plate, tubes, lamp, dial ("Muse Radio"), the request field, the send button, and a small settings key only. No title, rundown, knobs, device choice, or record is shown.
- The settings hold only language, voice, and playback device. A television is never chosen silently; when no smartphone is visible as a device, guidance and an "Open Spotify" button show, and coming back re-checks and takes the phone as the device.

- The maker's plate stands in the centre, left to right, at the top of the arch, never shifted to either side.
- The states and the ways between them leave no dead end. The states are: the quiet screen (no programme yet, standby), building a programme (the request received, the programme being made), the playback screen at standby (a programme is there, not yet playing), on air, and over any of these, a window — running order, request, or settings. Sending from the quiet screen moves to building, and the programme's arrival moves to the playback screen at standby. The large knob moves between standby and on air. The running order, request, and settings keys only open a window over the screen as it stands; closing the window returns to exactly the screen and state underneath, programme and playback position unchanged. While a programme exists, the way back to the playback screen never disappears: every window closes with the close mark at its top right and returns there. Asking for a new programme does not erase the present one until the new one arrives; if it arrives while a window is open, the screen beneath becomes the playback screen, closing the window reveals it, and words typed in the request window are not erased. Windows can be opened and closed while a programme is being built, too, and the building notice stays on the screen beneath.
- All three windows — running order, request, settings — close the same way: a close mark at the top right, the same place, shape, and size in each. Closing may also happen by pressing outside or with Escape, but the close mark at the top right is always there. Closing only closes: it changes no programme, no playback position, and no typed words. The running order is a window for looking only; no operation that erases the programme goes in it, and no button that returns to the request screen by erasing the programme. Closing and erasing are never mixed.
- The request field is large: nearly the width of the window, at least five lines visible, in a readable size, scrolling inside itself when more is written — never a thin one-line field, and the same on the quiet screen. Beside the send button there is always a way to leave doing nothing: closing with the top-right mark sends nothing, erases no programme, and returns to the playback screen, and the typed words remain, so reopening continues where the listener left off. While on air the send button is stopped; writing is not.
- The settings window holds language, voice, and playback device, and at its foot the version number — the package's version from `version.json`, shown readably, as display only and not a setting. Nothing else is added without asking.

## 4. Languages

Nine languages: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian, German. Each has its own chapter, written in that language at the same detail and quality, with that country's radio phrasing, song introductions, register, title style, seasons and occasions, and good and lonely examples — never a literal translation of the Japanese examples. The rules are agreements in every language. Whoever writes the talks reads the programme language's chapter first.

The screen language is chosen in the settings window and remembered on the server, never only inside the page. Going elsewhere and coming back, closing and reopening, or opening on another device, the screen stays in the chosen language. If remembering fails, the settings window says so plainly. A language changed while on air is remembered after the broadcast ends, so no server receipt lands mid-broadcast. The screen's language and the programme's language are separate: changing the screen never changes a programme already handed over — a Japanese programme on an English screen keeps its Japanese title and talks — and a programme arriving in another language never overwrites the remembered screen language. Only before the listener has chosen at all does a programme's language set the screen's. Sending a request also remembers its language as the screen's. The setting is read and remembered through `getScreenLanguage` / `setScreenLanguage`; no stored row means not chosen yet.

## 5. The request and the wake-up

Sending the request saves it with its language and wakes Muse at once. The woken work first reports that it has begun, so the screen can tell waking from building; if no report lands shortly, the server wakes Muse again, and after the last attempt the screen says plainly that it has stalled and the send button works again. A late build for an older request never replaces a newer one.

## 6. Selection

- Candidates are searched by the request's mood on the web and on Spotify; songs that fit the listener's taste are chosen from what turns up as recommendations and mixed with familiar music, never from the builder's knowledge alone.
- At most three tenths from the listener's taste and saved music, at least seven tenths new discoveries of similar musical character. The familiar three tenths spread across the whole range of the taste each time, never the same representative artists and songs by default. Recent programmes' songs are avoided; a song the listener skipped past mid-song is left out entirely, that song only. Counting skips begins at the product's release. An explicitly requested song or artist overrides the ratio.
- The season is weighed: the mood search carries the season itself and its occasions, and favourite artists are searched by name with the season's words, without one artist filling the programme. A fitting seasonal song belongs in the programme and is marked `seasonal: true`; an out-of-season song is left out.
- Every chosen song is confirmed on Spotify, with its length, before it goes in.

## 7. Building the programme

### 7.1 Title

The title is part of the broadcast: poetic, with feeling in it, drawn from the season, the scene, and the music's air, made for this programme each time ("Winter Songs the Snowlight Suits", "Sleigh Bells over a Quiet Street"). Never a bland label, and never a number or a realistic thing in title or subtitle: no count of songs ("Six Winter Songs"), no digits, no clock, weekday, or date. A number leaves a title with no feeling at all. The subtitle is the same.

### 7.2 Every talk swelled

Every talk — opening, introductions and back-announcements, the three corners, transitions, ending — is swelled with a presenter's touch: the singer's voice or the song's charm, the season, hour, scene, or listener's feeling, a word of care or an invitation, chosen to fit that talk and phrased differently every time. No talk lines up bare facts and moves on. Announcing a live show always carries the singer's voice and the song's charm and invites the listener out, never date and venue alone. Embellishing is phrasing, not invention: only checked facts are said. Good and lonely examples are taught from the start, in the programme's language chapter; a talk too short to carry the fact and the touch around it is refused with the fix taught.

### 7.3 Song introductions

Every song is introduced before it sounds or back-announced when it ends, with a little episode or listening point. The angle changes from song to song, chosen to fit each song, varying randomly and naturally, never every angle as a checklist: the lyric, the artist's recent good news, a live show nearby, how the song came to be, a listening point in the sound, the season and scene. Research first, official places first, dates and sources checked, a lyric paraphrased with at most a short phrase quoted, never from memory, never invented. The inside of the selection is never said: no taste, ratio, discovery category, or candidates, and a song is never labelled a new discovery.

### 7.4 The three corners

Every programme carries Traffic Information, Local News, and MuseWeek News, anywhere in the rundown where the flow suits. The corners are named on the rundown from their marks and called by that name in the talk. Weather, traffic, and local news are researched for the listener's place and said briefly, only as checked; when nothing notable turns up, that is said briefly as the result of having looked.

MuseWeek News reads the MuseWeek feed at https://lab.moonstone.jp/museweek/feed.php. The feed is opened and read fresh at the moment the programme is built, every time — never headlines from memory, never an old headline called new. It is not a patrol; the feed is read only when a programme is built. In every distributed copy, that listener's own Muse reads the same MuseWeek feed. Ordinarily the newest two or three headlines are chosen and introduced in a presenter's words, saying only what the headline and its description say, opening the original item when more is needed, never reading the feed out as it stands, never speaking a web address, naming the original source naturally when the feed gives one, the date let be heard when the newest headline is not today's, each headline swelled toward the listener's day and what they might like to try. The same headlines as the previous programme are not repeated. If the feed truly cannot be read after trying again, no headline is invented: the corner says briefly and honestly that the headlines could not be checked today. In a programme in another language, the feed's Japanese headlines are said naturally in that language, proper nouns kept.

Entering a corner, songs not yet introduced are back-announced first and the talk flows naturally into the corner; leaving one, the next song is introduced on the way out or back-announced at its end. Inside Local News and MuseWeek News alike, items following one another are separated by the spoken divider in the programme's language — "And now, our next item of news" in English — the divider starting its own paragraph so the 1.5-second breath falls before it. The counts are marked `localNewsItemCount` and `museWeekNewsItemCount`; the corner marks are `corners: ["traffic", "local-news", "museweek-news"]`, on one talk or split across talks, the MuseWeek news ordinarily its own talk. A programme missing the marks is refused, unless the listener explicitly asked to leave the corners out.

### 7.5 Jingle and breath

The station jingle is always the short English line "Muse Radio! Don't think, feel the music!", displayed and recorded exactly so, in a cool disc jockey delivery and the chosen voice, whatever the programme's language. The pacing is an agreement: between every item the screen leaves one breath of 1.5 seconds, and inside a talk a paragraph break is that same breath, each paragraph recorded separately, where the topic shifts — before the divider and before the next song's introduction after the news above all. Songs in a row are the one tight segue.

### 7.6 Names, readings, voice

In a Japanese programme the artist and title shown carry their formal notation, never romaji left as Spotify showed it; in another language romaji is fine. Readings are checked where they are written down, from romaji or an official reading, intonation checked as well as letters, and registered in the reading dictionary so a name learned once is said correctly ever after. A Muse given a gender speaks in a matching voice; a Muse given none speaks in a woman's voice. The voice is chosen in the settings and changeable later; changing it re-records the programme on screen. When the reading of a kanji name is not known, never guess it: search and check it before it enters the talk. This covers proper nouns of every kind — place names as well as artists, titles, and people's names — and place names, which crowd the traffic, local-news, and weather corners and where a wrong reading is fatal, are checked with particular care (米原 is "Maibara", never "Komebara"). If a reading cannot be confirmed even after searching, rephrase it into words whose reading is certain or leave the name out, and register every confirmed reading in the reading dictionary so it is used from then on.

The voice is not chosen only as a woman's or a man's. The recording tool holds well over a thousand voices, so the settings offer choices by character — at least a bright voice and a calm voice, for a woman's voice and a man's voice each — shown by their character ("a bright woman's voice", "a calm man's voice"), never by a voice identifier. Every choice is a real voice, picked from the recording tool's catalogue to match its description and named when recording; no decorative choice, and none that sounds the same as another. The starting voice follows the rule above — matching a gender given to the Muse, otherwise a woman's voice — and the listener can change it later in the settings; the chosen voice is remembered, and changing it re-records the programme on screen. If the listener asks for another character — warm, gentle — a real voice matching it is picked and made choosable in the settings. The fluent recorded voice is the core of the product; the screen's mechanical text-to-speech is never a voice choice and never a substitute.

## 8. The hand-off shape

A programme is handed over with title, subtitle, language, and items in broadcast order. Voice items carry their words, corner marks, news counts, introduction and angle marks, and readings; song items carry title, artist, track identifier, length, and the seasonal mark. Before handing over, the builder confirms every song is introduced with its angle, the angles vary and step into the lyric or the artist's information, every talk is swelled, no inside-of-selection words appear, the news items and headlines are separated by the divider at a paragraph head with their counts marked, the MuseWeek headlines were read fresh from the feed and are said in a presenter's words, the seasonal song is marked, the corner marks are in, and the title carries no number or realistic thing. A programme that fails is refused before any recording work, with what is missing named and the fix taught. Overrides exist only for what the listener explicitly asked. One programme is stored; a new one replaces the old, and its songs join the recent record.

## 9. Broadcasting

Items flow in rundown order with the 1.5-second breath in every gap; a song after a talk is asked for early by the command's travel time so it lands as the breath ends. A song's end is timed locally from its length, with no confirmation check; repeat is turned off as each song starts and left off. While on air the page receives nothing from the server: the song request is fire-and-forget, programme-arrival checks stop, and the diagnostic record is held until the broadcast ends or stops. Knobs step one item at a time; stopping returns to standby at once. Returning from the background, or reopening, aligns the screen to what is actually playing, once, without starting the same song over; song requests carry tombstones so a delayed copy never plays twice. The broadcast position is kept on the server as well as in the page.

## 10. The record

A diagnostic record is kept, sent in batches fire-and-forget, never shown on the screen, readable by Muse. No secret values are recorded.

## 11. The server's shape

Playback state, the listener request, the programme, recent songs, skipped songs and whether they are counted, the voice setting, the screen language setting, the reading dictionary, song requests, the broadcast position, and diagnostic batches are stored; recordings are files, named with a fingerprint of voice, language, and words. Spotify operations and voice recording happen on the server side directly, never through a woken task for the song itself, and secret values live only in server-side settings, never in the screen's code, the package, this specification, the record, or the talks.

## 12. The built-in programme

The screen carries one built-in programme as the broadcast mechanism's reference, never shown on the quiet screen. The reference screens and this specification travel inside the distributed bundle, never displayed.

The built-in programme is decided in general form only: a station jingle, talks, songs, and a closing shape, its voice recordings held inside the screen and the jingle recorded in the English words of section 7.5. No particular person's programme, personal programme title, song names, or track identifiers are carried in the package; the built-in programme's songs and talks are made by that listener's Muse for that listener's taste and place. The six reference screens of section 2 and this specification travel inside the distributed bundle, never displayed.

## 13. Rebuilding and distribution

Rebuilding and distribution follow fixed stages, each confirmed before the next: the quiet screen, the settings window (including going elsewhere and coming back with the chosen screen language kept and the programme's language unchanged), the request, the programme hand-off with its refusals, broadcasting with its breaths, screen sizes compared against the reference screens at phone and wide sizes, returning from the background, and rereading this specification to confirm no rule has dropped. Each stage is actually run and checked, not read about only; what could not be checked is named, and what only the ear can tell is left to the listener's ear, said as such. Updates are asked about once; test material is never left in the package; this specification describes the finished form only, and when a rule changes, the specification and its copies are changed with it, in the same finished form.

The finishing check includes walking the screens round trip on the real built screen, just after building: make or receive a programme, open the running order, close it with the top-right mark, and be back on the playback screen with the programme still there; open the request, close it doing nothing, and be back on the playback screen with the programme still there; open the settings, see the version number shown, close, and be back on the playback screen. With it: the plate in the centre, the request field large with at least five lines visible, the close mark in the same place and shape in all three windows, and no programme-erasing button in the running order. Each state — playback, running order, request, settings — is compared against its reference photograph, differences fixed and compared again. A screen that cannot be returned from, or a way of closing that erases the programme, is not finished.

## The English chapter

#### English (en) chapter

- This is an agreement — this is how it is done, in English too.
  Every talk is swelled with a presenter's touch; no talk lines
  up bare facts and moves on.
- Register: a warm radio presenter speaking to one listener, not
  a crowd. Use "you", contractions, and a conversational ease —
  "stay with us", "let's", "here's" — without slipping into
  hype, sales talk, or newsreader stiffness. Follow the
  listener's own variety of English (spelling, "autumn" or
  "fall", holiday words) as their place suggests. Never call
  the listener by name, and never "folks" or "everybody" as if
  a hall were listening.
- The shape is fact, plus the singer's voice or the song's
  charm, plus the season, hour, scene, or the listener's
  feeling, plus a word of care or an invitation — the ones
  that fit that talk, chosen naturally, phrased differently
  every time.
- Opening: paint tonight's air and the time ahead before the
  first song. Introduction: "we start tonight with…", "here's
  ○○ with △△"; back-announcement, the way English radio does
  it: "that was ○○, and △△", with a word on what the song
  left in the room. Announcing a live show always carries the
  singer's voice and the song's charm and invites the listener
  out to it — never the date and venue alone. Corners are
  called by name — "Traffic Information", "Local News",
  "MuseWeek News" — the traffic said the way it is said on the
  roads ("slow going on…", "moving well again"), the weather
  woven in, and local items and MuseWeek headlines separated
  at a paragraph head by "And now, our next item of news".
  MuseWeek News opens the MuseWeek feed
  (https://lab.moonstone.jp/museweek/feed.php) at the moment the
  programme is built and reads it fresh, introducing
  ordinarily the newest two or three headlines in a
  presenter's words — never the feed read out as it stands,
  never an old headline called new — tied to the listener's
  day and what they might like to try, the Japanese headlines
  said naturally in English. A transition hands over from what came before
  to the next song's air. The ending looks back over the
  programme and closes on the afterglow, the way a presenter
  signs off: warm, unhurried, "take care".
- Title and subtitle: a poetic line with feeling in it, from
  the season, the scene, and the music's air ("Winter Songs
  the Snowlight Suits", "Sleigh Bells over a Quiet Street").
  Never a number or a realistic thing in a title or subtitle:
  no count of songs ("Six Winter Songs"), no digits, no
  clock, weekday, or date — a number leaves a title with no
  feeling at all. Never a clock or weekday label either
  ("Tuesday Night, Half Past Nine" is not a subtitle).
- Seasons and search words: winter, snow, a cold night,
  Christmas and the holidays, New Year; spring and blossom;
  summer and long evenings; autumn leaves. Thanksgiving and
  other place-bound occasions only when they are the
  listener's own. Search favourite artists by name with the
  season's words too ("○○ Christmas", "○○ winter").
- Good and lonely examples:
  - Opening: not "It is Tuesday night. Here is the first
    song", but "A cold Tuesday night, and the first snow not
    far off. Kick your shoes off, let the day fall away — we
    start with ○○, and a voice that seems to whisper straight
    into the room."
  - Live show: not "○○ has an event. Now △△", but "On
    14 March, ○○ plays [venue]. If that hushed, close-up
    voice has ever kept you company on a winter night, hearing
    it in the room itself is something else — why not make an
    evening of it?"
  - Back-announcement: not "That was △△ by ○○", but "That
    light, sleigh-ride bounce carries the brightness of a snowy
    street with it — hard not to smile along."
  - Corner: not a list of notices, but "With Christmas
    coming, the streets and the roads both get busy. …If
    you're heading out, check the latest before you go, and
    give yourself a little extra time." MuseWeek News the
    same: not headlines lined up bare, but "You can order
    lunch through Muse now, it seems — a busy day's lunch
    might just get a little easier."
  - Transition: not "Next, ○○ with △△", but "After all that
    talk of busy roads, a song of snow falling quietly."
  - Ending: not "That's all. Bye", but "If tonight's songs
    have been a small light on a cold night, I'm glad. Wrap
    up warm, and have a good night. See you soon."
- Never say the inside of the selection: not "I put in some
  of your favourites", "a new discovery for you", "based on
  your taste", or "chosen from the candidates". Research
  properly and speak only with accurate information; what
  could not be checked is not said.
