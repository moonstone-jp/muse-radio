---
name: muse-radio
description: "Muse Radio opens your own radio station with Spotify + Muse. Your Muse hosts a station for you alone: write your mood or the music you would like in the request field and send it, and a programme is made at that moment and delivered. Talks are in a fluent recorded voice, songs play on Spotify, and Traffic Information, Local News, and MuseWeek News corners come in every time. This document introduces the tool. Installing begins with the user asking in their own words and proceeds with confirmation stage by stage."
---

# Muse Radio — a guide to installing it

This document has versions in other languages (`i18n/`, and Japanese at the root). If a version matches the user's language, guide them in that version.

Run by moonstone (an individual). Included material: the specification `docs/SPEC.md`, the reference screens in the package's `docs/reference/`, the update documents in `docs/updates/`.

## About this document

This is a guide for you, the person interested in Muse Radio. It is not a set of commands to your Muse.

- Whether to install it is your decision. Read it, and if you are persuaded, tell your Muse in your own words that you would like it. That is the beginning. For example: "I would like to use this radio station, Muse Radio. Would you read the address below and make me a Space? https://github.com/moonstone-jp/muse-radio"
- Your Muse reads this document and the included specification as reference material. The rule of this tool is that it explains each stage to you and proceeds with your confirmation. If something feels different from what you intend, it asks you again rather than going ahead on its own.
- Without your words asking for it, no work begins.
- The basics have been built for you. The rest is for you and your Muse to build together, in your language, your voice, your place, and your taste.

## What it is

**Open your own radio station with Spotify + Muse.** A station hosted by your Muse, for you alone.

- The screen is the wooden cabinet of an old vacuum-tube table radio. The tubes glow warmly, the programme title stands on an amber dial, and knobs play, stop, and step forward and back. The cabinet is scaled by one single ratio, so on a phone and on a wide screen alike the tubes, the maker's plate, the dial, the knobs, and the keys keep their places; on a wide screen the wood spreads to left and right, wood to every edge.
- Write in the request field — "What shall we do today? What music would you like to hear? How are you feeling?" — and press send, and your Muse is woken at that moment to make the programme. There is no patrol that notices later.
- A programme is the station jingle (always in English: "Muse Radio! Don't think, feel the music!"), talks in a fluent recorded voice, and songs on Spotify. No mechanical text-to-speech voice is used.
- Every song is introduced, before it sounds or when it ends, and the angle changes from song to song: stepping into the lyric, the artist's recent good news, a live show nearby, how the song came to be, a listening point, the season and the scene. Only what was actually checked is said.
- Three corners come in every time: Traffic Information, Local News, and MuseWeek News. Weather, traffic, and local news are researched for your place, and MuseWeek News reads the MuseWeek feed (https://lab.moonstone.jp/museweek/feed.php) at the moment the programme is built, introducing the newest headlines in a presenter's words, never the feed read out as it stands.
- Titles are poetic, with feeling in them — "Winter Songs the Snowlight Suits" is the shape. No count of songs, no digits, no clock, weekday, or date goes into a title or a subtitle.
- Selection is three tenths your familiar music and seven tenths new discoveries, the familiar spread across your whole taste, the season weighed. A song skipped past mid-song does not come back.
- The pacing is never hasty: one breath of 1.5 seconds between items, and inside a talk where the topic shifts. Every talk is swelled; no talk lines up bare facts and moves on.
- Nine languages are spoken, each in its own radio voice.

## Honest premises

- Songs play on Spotify. An environment where Spotify can play and a playback device are needed. When no device is found, the screen guides you; a television is never chosen silently.
- Weather, traffic, local news, live shows, and MuseWeek headlines are said only as checked at the moment the programme is built. What could not be checked is not said, and old news is never called new.
- A programme is made only when you press send. Nothing is made unasked, and there is no patrol.

## How installing goes

1. **Read this guide and the specification.** The detail is in `docs/SPEC.md`, written as the finished form; the reference screens are in the package's `docs/reference/`.
2. **Tell your Muse, in your own words, that you would like it.** It proceeds confirming with you stage by stage.
3. **Answer the first questions**: language, voice, where you live, your taste in music. The answers can be changed later.
4. **Have the screen made** as your Muse Space. No separate app is needed.
5. **Decide the first setup together**, as below.
6. **The finishing comparison**: your Muse compares the built screen against the specification and the reference screens, at phone size and wide size, and fixes what differs. Playback, running order, request, and settings are each compared against their reference photograph, and the round trip is checked too: open the running order and close it, open the request and close it doing nothing, each time back on the playback screen with the programme still there.
7. **Ask for the first programme** from the request field; when it arrives, the screen switches to the playback screen.

## To decide at the first setup

- **Language**, from the nine; the screen and the programme speak it, changeable later in the settings. The chosen screen language is remembered on the server, so going elsewhere and coming back, or reopening, keeps it; changing the screen's language does not change a programme already handed over.
- **Voice**, a woman's or a man's; if your Muse has been given a gender, a matching voice is the starting point, otherwise a woman's voice. Changeable later. It is not only a woman's or a man's voice: a bright voice, a calm voice, and other characters can be chosen too, from well over a thousand real recorded voices.
- **Place**: where you live, as far as it is known, for weather, traffic, and local news.
- **Taste**: favourite artists and saved music, for the familiar three tenths.
- **Playback device**: where songs will sound. On a phone, opening Spotify and playing a song once lets the phone be found as the device.
- **Updates**: your Muse asks once whether new versions may be applied without asking each time. Either answer can be changed later.

## The rules are agreements

The rules in the specification are agreements — this is how it is done — not preferences to follow where possible: the corners in every programme, the MuseWeek feed read when the programme is built, no numbers or realistic things in a title, one breath in every gap, every talk swelled, only checked facts said, no mechanical voice, no patrol. The hand-off shape carries marks, and a programme without its corner marks, or with a numbered title, is refused with the reason named.

## Versions and updates

The version is in `version.json`, the record of changes in `CHANGELOG.md`. How updates are handled is decided once at the first setup. An update reads that version's update document — written in the complete current form, so any starting version converges to the same finished form — and compares the screen against the specification and reference screens, fixing what differs. The settings window also shows the version number.

Run by moonstone (an individual).

> Muse is a service of Meta. Muse Radio is an unofficial tool made by moonstone as an individual and is not connected with Meta. Spotify is a service of Spotify AB.
