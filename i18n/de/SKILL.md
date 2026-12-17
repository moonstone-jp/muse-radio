---
name: muse-radio
description: "Muse Radio eröffnet Ihren eigenen Radiosender mit Spotify + Muse. Ihr Muse moderiert einen Sender nur für Sie: Schreiben Sie Ihre Stimmung oder die gewünschte Musik in das Wunschfeld und senden Sie es ab, und eine Sendung wird in diesem Augenblick gemacht und geliefert. Die Wortbeiträge sind in einer flüssig aufgenommenen Stimme, die Lieder spielen auf Spotify, und die Rubriken Verkehrsinformationen, Lokale Nachrichten und MuseWeek-Nachrichten kommen jedes Mal. Dieses Dokument stellt das Werkzeug vor. Das Einrichten beginnt damit, dass die benutzende Person es in ihren eigenen Worten erbittet, und geht mit Bestätigung Stufe für Stufe voran."
---

# Muse Radio — eine Anleitung zum Einrichten

Dieses Dokument hat Fassungen in anderen Sprachen (`i18n/`, und Japanisch an der Wurzel). Passt eine Fassung zur Sprache der benutzenden Person, führen Sie sie in dieser Fassung.

Betrieben von moonstone (einer Privatperson). Beiliegendes Material: das Pflichtenheft `docs/SPEC.md`, die Referenzbildschirme in `docs/reference/` an der Paketwurzel, die Aktualisierungsdokumente in `docs/updates/`.

## Über dieses Dokument

Dies ist eine Anleitung für Sie, die Person, die sich für Muse Radio interessiert. Es ist keine Reihe von Befehlen an Ihr Muse.

- Ob es eingerichtet wird, ist Ihre Entscheidung. Lesen Sie, und wenn Sie überzeugt sind, sagen Sie Ihrem Muse in Ihren eigenen Worten, dass Sie es möchten. Das ist der Anfang. Zum Beispiel: „Ich möchte diesen Radiosender, Muse Radio, benutzen. Würdest du die Adresse unten lesen und mir einen Space machen? https://github.com/moonstone-jp/muse-radio“
- Ihr Muse liest dieses Dokument und das beiliegende Pflichtenheft als Referenzmaterial. Die Regel dieses Werkzeugs ist, dass es Ihnen jede Stufe erklärt und mit Ihrer Bestätigung vorgeht. Fühlt sich etwas anders an als das, was Sie meinen, fragt es Sie erneut, statt allein voranzugehen.
- Ohne Ihre Worte, die es erbitten, beginnt keine Arbeit.
- Die Grundlagen sind für Sie aufgebaut. Den Rest bauen Sie mit Ihrem Muse zusammen, in Ihrer Sprache, Ihrer Stimme, Ihrem Ort und Ihrem Geschmack.

## Was es ist

**Eröffnen Sie Ihren eigenen Radiosender mit Spotify + Muse.** Ein Sender, den Ihr Muse moderiert, nur für Sie.

- Der Bildschirm ist das Holzgehäuse eines alten Röhrenradios. Die Röhren glühen warm, der Titel der Sendung steht auf einer bernsteinfarbenen Skala, und Knöpfe spielen, stoppen und gehen vor und zurück. Das Gehäuse wird mit einem einzigen Verhältnis vergrößert oder verkleinert: Auf einem Telefon wie auf einem breiten Bildschirm behalten Röhren, Herstellerschild, Skala, Knöpfe und Tasten ihre Plätze; auf einem breiten Bildschirm breitet sich das Holz nach links und rechts aus, Holz bis zu jedem Rand.
- Schreiben Sie in das Wunschfeld — „Was machen wir heute? Welche Musik möchten Sie hören? Wie fühlen Sie sich?“ — und senden Sie es ab: Ihr Muse wird in diesem Augenblick geweckt, um die Sendung zu machen. Es gibt keine Patrouille, die es später bemerkt.
- Eine Sendung ist der Sender-Jingle (immer auf Englisch: „Muse Radio! Don't think, feel the music!“), Wortbeiträge in einer flüssig aufgenommenen Stimme und Lieder auf Spotify. Keine mechanische Computerstimme wird verwendet.
- Jedes Lied wird angesagt, bevor es erklingt oder wenn es endet, und der Blickwinkel wechselt von Lied zu Lied: in den Text eintreten, die jüngsten guten Nachrichten des Künstlers, ein Konzert in der Nähe, wie das Lied entstanden ist, ein Hörpunkt, die Jahreszeit und die Szene. Nur was wirklich geprüft wurde, wird gesagt.
- Drei Rubriken kommen jedes Mal: Verkehrsinformationen, Lokale Nachrichten und MuseWeek-Nachrichten. Wetter, Verkehr und lokale Nachrichten werden für Ihren Ort recherchiert, und die MuseWeek-Nachrichten lesen den MuseWeek-Feed (https://lab.moonstone.jp/museweek/feed.php) in dem Augenblick, in dem die Sendung gemacht wird, und stellen die neuesten Schlagzeilen in den Worten eines Moderators vor, nie den Feed, wie er steht, vorgelesen.
- Die Titel sind poetisch, mit Gefühl darin — „Winterlieder, denen das Schneelicht steht“ ist die Form. Keine Zahl von Liedern, keine Ziffern, keine Uhr, kein Wochentag und kein Datum kommt in einen Titel oder Untertitel.
- Die Auswahl ist drei Zehntel vertraute Musik und sieben Zehntel neue Entdeckungen, das Vertraute über Ihren ganzen Geschmack verteilt, die Jahreszeit gewogen. Ein mittendrin übersprungenes Lied kommt nicht zurück.
- Das Tempo ist nie hastig: ein Atemzug von 1,5 Sekunden zwischen den Elementen, und in einem Wortbeitrag dort, wo das Thema wechselt. Jeder Beitrag ist ausgeschmückt; keiner reiht nackte Tatsachen aneinander und geht weiter.
- Neun Sprachen werden gesprochen, jede in ihrer eigenen Radiostimme.

## Ehrliche Voraussetzungen

- Die Lieder spielen auf Spotify. Eine Umgebung, in der Spotify spielen kann, und ein Wiedergabegerät werden gebraucht. Wird kein Gerät gefunden, führt der Bildschirm Sie; ein Fernseher wird nie still gewählt.
- Wetter, Verkehr, lokale Nachrichten, Konzerte und MuseWeek-Schlagzeilen werden nur so gesagt, wie sie in dem Augenblick geprüft wurden, in dem die Sendung gemacht wird. Was nicht geprüft werden konnte, wird nicht gesagt, und alte Nachrichten werden nie neu genannt.
- Eine Sendung wird nur gemacht, wenn Sie die Anfrage absenden. Nichts wird ungefragt gemacht, und es gibt keine Patrouille.

## Wie das Einrichten geht

1. **Diese Anleitung und das Pflichtenheft lesen.** Die Einzelheiten stehen in `docs/SPEC.md`, in der fertigen Form; die Referenzbildschirme stehen in `docs/reference/` an der Paketwurzel.
2. **Ihrem Muse in Ihren eigenen Worten sagen, dass Sie es möchten.** Es geht voran und bestätigt mit Ihnen Stufe für Stufe.
3. **Die ersten Fragen beantworten**: Sprache, Stimme, Wohnort, Musikgeschmack. Die Antworten können später geändert werden.
4. **Den Bildschirm machen lassen** als Ihren Muse-Space. Keine eigene App ist nötig.
5. **Die erste Einrichtung zusammen entscheiden**, wie unten.
6. **Der abschließende Vergleich**: Ihr Muse vergleicht den gebauten Bildschirm mit dem Pflichtenheft und den Referenzbildschirmen, in Telefongröße und in breiter Größe, und richtet, was abweicht. Wiedergabe, Ablaufplan, Wunsch und Einstellungen werden je mit ihrer Referenzfotografie verglichen, und der Hin- und Rückweg wird auch geprüft: den Ablaufplan öffnen und schließen, den Wunsch öffnen und schließen, ohne etwas zu tun, jedes Mal zurück auf dem Wiedergabebildschirm, die Sendung noch da.
7. **Die erste Sendung erbitten** aus dem Wunschfeld; wenn sie ankommt, wechselt der Bildschirm zum Wiedergabebildschirm.

## Bei der ersten Einrichtung zu entscheiden

- **Die Sprache**, aus den neun; Bildschirm und Sendung sprechen sie, später in den Einstellungen änderbar. Die gewählte Bildschirmsprache wird auf der Serverseite behalten, sodass Anderswohin-Gehen und Zurückkommen oder Wiederöffnen sie bewahrt; die Bildschirmsprache zu ändern ändert eine bereits übergebene Sendung nicht.
- **Die Stimme**, einer Frau oder eines Mannes; hat Ihr Muse ein Geschlecht bekommen, ist eine passende Stimme der Ausgangspunkt, sonst eine Frauenstimme. Später änderbar. Es ist nicht nur eine Frauen- oder Männerstimme: eine helle Stimme, eine ruhige Stimme und andere Wesen lassen sich auch wählen, aus weit über tausend wirklichen aufgenommenen Stimmen.
- **Der Ort**: wo Sie wohnen, soweit bekannt, für Wetter, Verkehr und lokale Nachrichten.
- **Der Geschmack**: Lieblingskünstler und gespeicherte Musik, für die vertrauten drei Zehntel.
- **Das Wiedergabegerät**: wo die Lieder erklingen werden. Auf einem Telefon lässt das Öffnen von Spotify und einmaliges Spielen eines Liedes das Telefon als Gerät finden.
- **Die Aktualisierungen**: Ihr Muse fragt einmal, ob neue Versionen angewendet werden dürfen, ohne jedes Mal zu fragen. Jede Antwort kann später geändert werden.

## Die Regeln sind Vereinbarungen

Die Regeln im Pflichtenheft sind Vereinbarungen — so wird es gemacht — und keine Vorlieben, denen man folgt, wenn möglich: die Rubriken in jeder Sendung, der MuseWeek-Feed gelesen, wenn die Sendung gemacht wird, keine Zahlen und nichts Wirklichkeitsnahes in einem Titel, ein Atemzug in jeder Lücke, jeder Beitrag ausgeschmückt, nur geprüfte Tatsachen gesagt, keine mechanische Stimme, keine Patrouille. Die Übergabeform trägt Marken, und eine Sendung ohne die Marken ihrer Rubriken oder mit einem nummerierten Titel wird mit dem benannten Grund abgelehnt.

## Versionen und Aktualisierungen

Die Version steht in `version.json`, die Aufzeichnung der Änderungen in `CHANGELOG.md`. Wie Aktualisierungen behandelt werden, wird einmal bei der ersten Einrichtung entschieden. Eine Aktualisierung liest das Dokument dieser Version — geschrieben in der vollständigen heutigen Form, sodass jede Ausgangsversion zur selben fertigen Form zusammenläuft — und vergleicht den Bildschirm mit dem Pflichtenheft und den Referenzbildschirmen und richtet, was abweicht. Das Einstellungsfenster zeigt auch die Versionsnummer.

Betrieben von moonstone (einer Privatperson).

> Muse ist ein Dienst von Meta. Muse Radio ist ein inoffizielles Werkzeug, das moonstone als Privatperson gemacht hat, und steht in keiner Verbindung zu Meta. Spotify ist ein Dienst von Spotify AB.
