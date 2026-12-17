# 3D-Bibel-Museum · Freie Blender-Modelle

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <b>Deutsch</b> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

Bearbeitbare Blender-Modelle von Orten der Bibel und der frühen Kirchengeschichte. Zu jedem zitierten Werk gibt es einen Nachweis und einen Link zum Original. Es sind die Modelle hinter dem Online-Museum **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=de)**.

**[Museum besuchen](https://3dbiblemuseum.org/?lang=de)** · **[Durch den Zweiten Tempel gehen](https://3dbiblemuseum.org/jerusalem?lang=de)** · **[Prüfen, korrigieren oder beitragen](#prüfen-korrigieren-oder-beitragen)**

![Vorhalle und innerer Vorhof des Zweiten Tempels](previews/second-temple.jpg)

| Das Große Theater, Mitte des 1. Jahrhunderts | Das Große Theater, Mitte des 2. Jahrhunderts | Die Johannesbasilika, spätes 6. Jahrhundert |
| --- | --- | --- |
| ![Das Theater von Ephesos zur Zeit des Paulus](previews/great-theatre-1st-century.jpg) | ![Das umgebaute römische Theater](previews/great-theatre-2nd-century.jpg) | ![Die Kuppelbasilika auf dem Ayasoluk-Hügel](previews/basilica-of-st-john.jpg) |

## Modelle

| Ort | Gebäude | Mit Umgebung | Nachweise |
| --- | --- | --- | --- |
| Jerusalem, um 66 n. Chr. | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [Zitierte Werke](models/01-jerusalem-second-temple/CREDITS.md) |
| Ephesos, Mitte des 1. Jahrhunderts | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [Zitierte Werke](models/02-ephesus/CREDITS.md) |
| Ephesos, Mitte des 2. Jahrhunderts | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [Zitierte Werke](models/02-ephesus/CREDITS.md) |
| Ephesos, spätes 6. Jahrhundert | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [Zitierte Werke](models/02-ephesus/CREDITS.md) |

Der Zweite Tempel und [Ephesos](https://3dbiblemuseum.org/ephesus?lang=de) sind auf der Website zugänglich. Die Modelle können Sie auch hier herunterladen.

Die Website, der Audioguide und die Filme gibt es in neun Sprachen: Englisch, Hebräisch, Griechisch, Deutsch, Spanisch, Portugiesisch, Französisch sowie Chinesisch in traditioneller und vereinfachter Schrift.

## Ein Modell öffnen

Klicken Sie auf der [Startseite des Repositorys](https://github.com/leveo/3dbiblemuseum-open-source) auf **Code › Download ZIP**, um alle Modelle herunterzuladen (etwa 200 MB). Git brauchen Sie dafür nicht. Für eine einzelne Datei wählen Sie sie oben in der Tabelle aus und klicken auf **Download raw file**. Verwenden Sie Blender 5.2 oder neuer. Die Texturen sind in jeder Gebäudedatei enthalten. Eine Datei mit Umgebung ist mit der Gebäudedatei daneben verknüpft. Lassen Sie deshalb beide im selben Ordner.

- Eine Einheit entspricht einem Meter, die Z-Achse zeigt nach oben.
- Sammlungen (collections) trennen die rekonstruierte Bausubstanz von vermuteten Ergänzungen und Ausstellungsobjekten.
- In den Gebäudedateien hat jedes Objekt in seinen benutzerdefinierten Eigenschaften eine `id`, das zugehörige Bauteil `component` und einen Titel `title`.
- Blenden Sie beim Zweiten Tempel immer nur einen Eingang der Vorhalle ein: `B · 14A` oder beide Sammlungen `14B`. Sie folgen unterschiedlichen antiken Berichten. Beim Öffnen ist `14A` zu sehen.
- In derselben Datei öffnet **Scene › Custom Properties › Walk openings** die Türen des Tempels und zieht den vorderen Vorhang zur Seite.
- Das Innere des Allerheiligsten folgt der Mischna: zwei Vorhänge, mit Goldblech verkleidete Wände und ein niedriger Stein. Wo der Text weder Maße noch Muster nennt, sind die Einzelheiten unser Vorschlag.
- In der Halle davor stehen der Leuchter, der Tisch mit den Broten und der Räucheraltar. Ihre Anordnung geben die Bibel und rabbinische Texte an. Die genauen Abstände sind unsere Wahl.
- Der Hohepriester steht neben dem großen Altar, mit einem Schaf für das Brandopfer, und noch einmal in der Halle. Sechs weitere Opfergaben sind in `B · 11B` ausgeblendet. Zeigen Sie immer nur eine an und blenden Sie das Schaf aus.
- In den Dateien mit Umgebung stehen auf der Zeitleiste Markierungen für Jahreszeiten und Sonnenstände.

## Wie verlässlich sind die Modelle?

Es handelt sich um Rekonstruktionen auf der Grundlage der Forschung, nicht um Vermessungen. Von jedem Gebäude ist vieles verloren. Wo die Belege enden, ist die Form unser Vorschlag. Über manche Teile sind sich Fachleute uneinig, und wir mussten uns für eine Lösung entscheiden. Häuser, Bäume und Bepflanzung in der Umgebung dienen nur der Veranschaulichung. Niemand von den genannten Verfassern und Institutionen hat diese Arbeit geprüft oder gebilligt, und auch unabhängige Fachleute haben die Modelle noch nicht geprüft.

Die Modelle entstanden für das 3D-Bibel-Museum mit OpenAI Codex, Claude von Anthropic, Blender und Python. Beim Zweiten Tempel entstanden der Hohepriester, einige Tiere und die Schalen mit Mehl aus Netzen, die mit Tripo Studio erzeugt wurden. Schaf und Stier sind Bearbeitungen von CC0-Modellen von Grab3D, die Bäume in allen Umgebungen wurden mit ProcThreeTree erzeugt. Die [Nachweise](models/01-jerusalem-second-temple/CREDITS.md) nennen dieses Material und seine Bedingungen.

Diese Übersetzung ist mit KI-Unterstützung entstanden. Eine unabhängige fachliche und muttersprachliche Prüfung steht noch aus.

## Prüfen, korrigieren oder beitragen

Wir wünschen uns, dass Fachleute diese Modelle auf die Probe stellen. Wenn Sie in der Archäologie, der Alten Geschichte, der Bibelwissenschaft, der Judaistik, der Architektur oder der Denkmalpflege arbeiten, hilft uns Ihr Urteil am meisten. Auch Museen und erfahrene 3D-Modellierer sind herzlich willkommen.

- **Prüfen.** Vergleichen Sie ein Maß, eine Mauer oder ein ganzes Gebäude mit den Belegen. Sagen Sie uns, was standhält und was nicht.
- **Korrigieren.** Sagen Sie uns, was falsch ist und welche Quelle das zeigt.
- **Beitragen.** Bringen Sie eine Veröffentlichung ein, die wir übersehen haben, eigene Forschung, eine bessere Deutung eines Plans oder eine Idee für einen neuen Ort.

Bitte [eröffnen Sie ein Issue](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) und nennen Sie das Modell, die `id` des Objekts und eine Quelle, die wir prüfen können. Wenn Sie uns lieber vertraulich schreiben, nutzen Sie das [Formular auf der Website](https://3dbiblemuseum.org/about?lang=de&kind=review#contribute) oder die Adresse [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

Im Modus [Forschen](https://3dbiblemuseum.org/jerusalem?lang=de&audience=research) zeigt der Zweite Tempel zu jedem Teil die Belege, andere Deutungen und das, was noch unbekannt ist. [Über uns](https://3dbiblemuseum.org/about?lang=de) erklärt, wie wir arbeiten und woran KI beteiligt war.

**Wie es weitergeht.** Wir gleichen jeden Hinweis mit seiner Quelle ab. Fertige Ausgaben werden aus der Werkstatt des Museums hierher exportiert. Eine Korrektur erscheint deshalb mit der nächsten Ausgabe. Aus demselben Grund schlagen Sie Änderungen an einer `.blend`-Datei bitte als Issue und nicht als Pull Request vor.

Auf Wunsch nennen wir Sie in den Nachweisen. Was Sie einsenden, gehört weiterhin Ihnen. Mit der Einsendung erlauben Sie uns, es in den Ausstellungen, in unseren Veröffentlichungen und in diesen Modellen unter der jeweils geltenden Lizenz zu verwenden.

## Lizenz

Copyright (C) 2026 3dbiblemuseum.

Die Modelle, Texturen und Vorschaubilder stehen unter der Lizenz [Creative Commons Namensnennung-Share Alike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/deed.de) (CC BY-SA 4.0). Sie dürfen sie teilen und bearbeiten, auch kommerziell, wenn Sie

- die Urheber nennen und auf die Lizenz verlinken
- angeben, was Sie geändert haben
- ein bearbeitetes Modell unter derselben Lizenz weitergeben.

Ein Nachweis zum Kopieren:

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**Für Bilder und Videos genügt der Nachweis.** Das ist eine zusätzliche Erlaubnis von uns: Was Sie aus den Modellen rendern, etwa eine Folie, ein Video oder eine gedruckte Seite, muss nicht unter derselben Lizenz stehen.

Diese Zusammenfassung ist keine Rechtsberatung. Maßgeblich ist [`LICENSE`](LICENSE).

Die in den Nachweisen genannten Werke gehören ihren Urhebern und behalten ihre eigenen Bedingungen. Jede `.blend`-Datei enthält dieselben Nachweise in einem Textblock namens `LICENCE AND CREDITS`.
