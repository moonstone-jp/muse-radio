# Muse Radio

Other languages are in `i18n/` and the Japanese original is at the root: [日本語](../../README.md)／[Français](../fr/README.md)／[简体中文](../zh-Hans/README.md)／[繁體中文](../zh-Hant/README.md)／[한국어](../ko/README.md)／[Español](../es/README.md)／[Italiano](../it/README.md)／[Deutsch](../de/README.md)

**Open your own radio station with Spotify + Muse.**

Muse Radio is a radio station hosted by your Muse, for you alone. The screen is the wooden cabinet of an old vacuum-tube table radio: the tubes glow warmly and the programme title stands on an amber dial. Write in the request field — "What shall we do today? What music would you like to hear? How are you feeling?" — and press send, and your Muse is woken at that moment to make a programme for you and deliver it to the screen. There is no patrol. It begins when you press.

A programme is built from the station jingle, talks in a fluent recorded voice, and songs played on Spotify. No mechanical text-to-speech voice is used. Every song is introduced, with the angle changing from song to song, and every programme carries three corners: Traffic Information, Local News, and MuseWeek News, introducing the newest MuseWeek headlines. Titles are poetic, with feeling in them; no numbers and no realistic things go into a title.

The basics have been built for you. The rest is for you and your Muse to build together — your language, your voice, your place and your taste, until it becomes your station.

- Nine languages are spoken: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian, and German, each in its own radio voice, never a literal translation of the Japanese examples. The chosen screen language is remembered on the server and stays chosen when you go elsewhere and come back or reopen; it is separate from the programme's language.
- Selection is three tenths your familiar music and seven tenths new discoveries, the familiar three tenths spread across the whole range of your taste, with the season weighed too. A song you skip past mid-song does not come back.
- MuseWeek News reads the MuseWeek feed (https://lab.moonstone.jp/museweek/feed.php) at the moment the programme is built and introduces the newest headlines in a presenter's words. Your Muse reads the feed each time.
- The pacing is never hasty: one breath of 1.5 seconds between every item, and every talk is swelled with a presenter's touch. No talk lines up bare facts and moves on.

Your screen is made as a Muse Space, a radio station of your own inside your usual Muse. No separate app is needed. Songs play on Spotify, so an environment where Spotify can play and a playback device (a smartphone, a computer) are needed.

Run by moonstone (an individual). Licence: Apache License 2.0 (the included `LICENSE`).

> Muse is a service of Meta. Muse Radio is an unofficial tool made by moonstone as an individual and is not connected with Meta. Spotify is a service of Spotify AB.

## To install it

First read the guide for the person installing it.

- **The guide: [SKILL.md](SKILL.md)**
- The detail of how it is made is in the specification, written as the finished form: [docs/SPEC.md](docs/SPEC.md). The reference screens are in the package's `docs/reference/`.

Installing begins with you telling your Muse, in your own words, that you would like it. For example:

> I would like to use this radio station, Muse Radio. Would you read the address below and make me a Space?
> https://github.com/moonstone-jp/muse-radio

Your Muse builds the screen as your Space, confirming with you stage by stage. The basics have been built; the rest is for you and your Muse to build together.

## How to take it in

This package is distributed in the Agent Skills form, a set with `SKILL.md` as its entrance. Put the whole folder containing `SKILL.md` into your agent's skills place, keeping `docs/` and `i18n/` alongside it in the same arrangement.

## Contents

| Place | What it is |
|---|---|
| `SKILL.md` | The human entrance: the guide and the rules |
| `docs/SPEC.md` | The specification in this language, written as the finished form, with the scaling rule and this language's chapter |
| `docs/reference/` (package root) | Reference screens (phone, wide, playback, rundown, request, settings) |
| `docs/updates/` (package root) | A document for each version's update, in its complete current form |
| `version.json` | The current version |
| `CHANGELOG.md` | The record of changes |

## Versions

The version is published in `version.json` and the record of changes in `CHANGELOG.md`. How updates are handled is decided once, at the first setup: if automatic updates are agreed, later updates are applied without asking and reported when done; otherwise your Muse proposes each new version and applies it with your agreement. Either way it can be changed later. An update reads that version's update document and compares the screen against the specification and the reference screens, fixing what differs.
