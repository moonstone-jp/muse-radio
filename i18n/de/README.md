# Muse Radio

Die anderen Sprachen stehen in `i18n/`, das japanische Original an der Wurzel: [日本語](../../README.md)／[English](../en/README.md)／[Français](../fr/README.md)／[简体中文](../zh-Hans/README.md)／[繁體中文](../zh-Hant/README.md)／[한국어](../ko/README.md)／[Español](../es/README.md)／[Italiano](../it/README.md)

**Eröffnen Sie Ihren eigenen Radiosender mit Spotify + Muse.**

Muse Radio ist ein Radiosender, den Ihr Muse moderiert, nur für Sie. Der Bildschirm ist das Holzgehäuse eines alten Röhrenradios: Die Röhren glühen warm, und der Titel der Sendung steht auf einer bernsteinfarbenen Skala. Schreiben Sie in das Wunschfeld — „Was machen wir heute? Welche Musik möchten Sie hören? Wie fühlen Sie sich?“ — und senden Sie es ab: Ihr Muse wird in diesem Augenblick geweckt, um eine Sendung für Sie zu machen und sie auf den Bildschirm zu liefern. Es gibt keine Patrouille. Es beginnt, wenn Sie drücken.

Eine Sendung besteht aus dem Sender-Jingle, Wortbeiträgen in einer flüssig aufgenommenen Stimme und Liedern, die auf Spotify spielen. Keine mechanische Computerstimme wird verwendet. Jedes Lied wird angesagt, mit einem Blickwinkel, der von Lied zu Lied wechselt, und jede Sendung trägt drei Rubriken: Verkehrsinformationen, Lokale Nachrichten und MuseWeek-Nachrichten, die die neuesten MuseWeek-Schlagzeilen vorstellen. Die Titel sind poetisch, mit Gefühl darin; keine Zahlen und nichts Wirklichkeitsnahes kommt in einen Titel.

Die Grundlagen sind für Sie aufgebaut. Den Rest bauen Sie mit Ihrem Muse zusammen — Ihre Sprache, Ihre Stimme, Ihr Ort und Ihr Geschmack, bis es Ihr Sender wird.

- Neun Sprachen werden gesprochen: Japanisch, Englisch, Französisch, vereinfachtes Chinesisch, traditionelles Chinesisch, Koreanisch, Spanisch, Italienisch und Deutsch, jede in ihrer eigenen Radiostimme, nie eine wörtliche Übersetzung der japanischen Beispiele. Die gewählte Bildschirmsprache wird auf der Serverseite behalten und bleibt gewählt, wenn man anderswohin geht und zurückkommt oder wieder öffnet; sie ist von der Sendungssprache getrennt.
- Die Auswahl ist drei Zehntel vertraute Musik und sieben Zehntel neue Entdeckungen, die vertrauten drei Zehntel über die ganze Breite Ihres Geschmacks verteilt, die Jahreszeit ebenfalls gewogen. Ein Lied, das Sie mittendrin überspringen, kommt nicht zurück.
- Die MuseWeek-Nachrichten lesen den MuseWeek-Feed (https://lab.moonstone.jp/museweek/feed.php) in dem Augenblick, in dem die Sendung gemacht wird, und stellen die neuesten Schlagzeilen in den Worten eines Moderators vor. Ihr Muse liest den Feed jedes Mal.
- Das Tempo ist nie hastig: ein Atemzug von 1,5 Sekunden zwischen jedem Element, und jeder Wortbeitrag ist mit einer Moderatoren-Note ausgeschmückt. Kein Beitrag reiht nackte Tatsachen aneinander und geht weiter.

Ihr Bildschirm wird als Muse-Space gemacht, ein eigener Sender in Ihrem gewohnten Muse. Keine eigene App ist nötig. Die Lieder spielen auf Spotify, also werden eine Umgebung, in der Spotify spielen kann, und ein Wiedergabegerät (ein Telefon, ein Computer) gebraucht.

Betrieben von moonstone (einer Privatperson). Lizenz: Apache License 2.0 (die beiliegende `LICENSE`).

> Muse ist ein Dienst von Meta. Muse Radio ist ein inoffizielles Werkzeug, das moonstone als Privatperson gemacht hat, und steht in keiner Verbindung zu Meta. Spotify ist ein Dienst von Spotify AB.

## Zum Einrichten

Lesen Sie zuerst die Anleitung für die Person, die es einrichtet.

- **Die Anleitung: [SKILL.md](SKILL.md)**
- Die Einzelheiten der Bauweise stehen im Pflichtenheft, geschrieben in der fertigen Form: [docs/SPEC.md](docs/SPEC.md). Die Referenzbildschirme stehen in `docs/reference/` an der Wurzel des Pakets.

Das Einrichten beginnt damit, dass Sie Ihrem Muse in Ihren eigenen Worten sagen, dass Sie es möchten. Zum Beispiel:

> Ich möchte diesen Radiosender, Muse Radio, benutzen. Würdest du die Adresse unten lesen und mir einen Space machen?
> https://github.com/moonstone-jp/muse-radio

Ihr Muse baut den Bildschirm als Ihren Space und bestätigt mit Ihnen Stufe für Stufe. Die Grundlagen sind aufgebaut; den Rest bauen Sie mit Ihrem Muse zusammen.

## Wie man es hereinnimmt

Dieses Paket wird in der Form der Agent Skills verteilt, ein Satz mit `SKILL.md` als Eingang. Legen Sie den ganzen Ordner mit `SKILL.md` an den Fähigkeiten-Platz Ihres Agenten und behalten Sie `docs/` und `i18n/` daneben in derselben Anordnung.

## Inhalt

| Ort | Was es ist |
|---|---|
| `SKILL.md` | Der menschliche Eingang: die Anleitung und die Regeln |
| `docs/SPEC.md` | Das Pflichtenheft in dieser Sprache, in der fertigen Form, mit der Vergrößerungsregel und dem Kapitel dieser Sprache |
| `docs/reference/` (Paketwurzel) | Referenzbildschirme (Telefon, breit, Wiedergabe, Ablaufplan, Wunsch, Einstellungen) |
| `docs/updates/` (Paketwurzel) | Ein Dokument für die Aktualisierung jeder Version, in ihrer vollständigen heutigen Form |
| `version.json` | Die heutige Version |
| `CHANGELOG.md` | Die Aufzeichnung der Änderungen |

## Versionen

Die Version wird in `version.json` veröffentlicht, die Aufzeichnung der Änderungen in `CHANGELOG.md`. Wie Aktualisierungen behandelt werden, wird einmal entschieden, bei der ersten Einrichtung: Sind automatische Aktualisierungen vereinbart, werden spätere ohne Fragen angewendet und nach Fertigstellung gemeldet; sonst schlägt Ihr Muse jede neue Version vor und wendet sie mit Ihrer Zustimmung an. Beides kann später geändert werden. Eine Aktualisierung liest das Dokument dieser Version und vergleicht den Bildschirm mit dem Pflichtenheft und den Referenzbildschirmen und richtet, was abweicht.
