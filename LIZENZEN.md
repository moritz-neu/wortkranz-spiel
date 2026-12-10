# Lizenzen fremder Bestandteile

Stand: 9. Dezember 2026 · Die Lizenzdurchsicht mit Fundstellen steht in [docs/quellen.md](docs/quellen.md).

Der Spielcode ist selbst geschrieben. Oberfläche, Münzen und Spielstand kommen aus dem eigenen Baukasten morry-kern; die Android-App nutzt Capacitor (siehe unten). Als Schrift dient die Systemschrift des Geräts; es gibt keine fremden Bilder oder Töne. Der Zufallsgenerator „mulberry32“ ist ein gemeinfreier Algorithmus (Tommy Ettinger), hier selbst umgesetzt.

Fremde Inhalte sind allein die Quellen der Wortlisten. Die Rohdateien liegen nicht im Projekt (`daten/roh/` ist von Git ausgenommen); ausgeliefert werden nur die daraus gebauten Listen in `daten/woerter/` und die Level in `daten/level/`.

## Deutsch

| Quelle | Wofür | Lizenz | Pflicht |
|---|---|---|---|
| enz/german-wordlist (https://github.com/enz/german-wordlist) | Welche Wortformen gültig sind | CC0 1.0 Universal | Keine |
| Leipzig Corpora Collection, Universität Leipzig (https://wortschatz.uni-leipzig.de/de/download): deutsche Nachrichten 2023 und 2024, deutsche Wikipedia 2021, je 1 Mio. Sätze | Wie häufig ein Wort ist (Reihenfolge und Auswahl der Lösungswörter) | CC BY | Namensnennung |
| LDNOOBW, „List of Dirty, Naughty, Obscene, and Otherwise Bad Words“ (https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words), Datei `de` | Hinweis auf heikle Wörter bei der Durchsicht | CC BY 4.0 | Namensnennung |

Wortart, Grundform und Kennzeichnungen (regional, veraltet, derb und so weiter) stammen aus keiner fremden Quelle: Die Liste `daten/merkmale/de.tsv` ist im Projekt entstanden. Die Sperrliste `daten/sperrliste/de.txt` ebenso.

## Englisch

| Quelle | Wofür | Lizenz | Pflicht |
|---|---|---|---|
| SCOWL (Spell Checker Oriented Word Lists), Ausgabe 2026.02.25, von Kevin Atkinson (https://github.com/en-wl/wordlist) | Gültige Wörter bis Größe 80, Geläufigkeit, Wortart, amerikanische und britische Schreibweise | Erlaubnisvermerk, siehe unten | Vermerk mitliefern |
| ENABLE2K (Enhanced North American Benchmark Lexicon), Alan Beale und andere | Weitere gültige Wörter | Gemeinfrei | Keine; Dank erbeten |
| Leipzig Corpora Collection: englische Nachrichten 2024, 1 Mio. Sätze | Häufigkeit | CC BY | Namensnennung |
| LDNOOBW, Datei `en` | Hinweis auf heikle Wörter bei der Durchsicht | CC BY 4.0 | Namensnennung |

Aus SCOWL werden nur Wortlisten bis Größe 80 ohne australische Einträge erzeugt. Dafür genügt laut der Datei `Copyright` der Quelle der folgende Vermerk; die weiteren Vermerke (Australisch, UKACD) betreffen uns nicht.

## Wortlaut für die Lizenzseite der App

> **Wortlisten**
>
> Deutsche Wortformen: german-wordlist von Markus Enzenberger und Mitwirkenden, CC0.
>
> Worthäufigkeiten: Leipzig Corpora Collection, Universität Leipzig, https://wortschatz.uni-leipzig.de, Lizenz CC BY. D. Goldhahn, T. Eckart, U. Quasthoff: Building Large Monolingual Dictionaries at the Leipzig Corpora Collection: From 100 to 200 Languages. In: Proceedings of the 8th International Language Resources and Evaluation (LREC'12), 2012.
>
> Hinweise auf heikle Wörter: List of Dirty, Naughty, Obscene, and Otherwise Bad Words, Shutterstock und Mitwirkende, CC BY 4.0, https://creativecommons.org/licenses/by/4.0/.
>
> Englische Wörter: SCOWL und ENABLE2K.
>
> Copyright 2000-2026 by Kevin Atkinson
>
> Permission to use, copy, modify, distribute, and sell any part of SCOWLv2, or word lists created from it, is hereby granted without fee, provided that the above copyright notice appears in all copies and that both the above copyright notice and this notice appear in supporting documentation. Kevin Atkinson makes no representations about the suitability of this database for any purpose. It is provided "as is" without express or implied warranty.
>
> SCOWL is derived from many sources, most of which are in the Public Domain. Data from the Corpus of Contemporary American English (COCA) was also used.
>
> All data from COCA comes from 3-gram data that is not freely available; however, the usage is within the rights given by the NDA that was signed when purchasing the data. More information on COCA is available at https://www.english-corpora.org/coca/.
>
> The primary source of words for SCOWL comes from 12dicts and ENABLE2K. Both are in the Public Domain, but Alan Beale <biljir@pobox.com> deserves special credit as he is the author of 12dicts and a major contributor to ENABLE2K. In addition, he gave me an incredible amount of feedback and created a number of special lists in order to help improve the overall quality of SCOWL.

Die Namensnennung für enz/german-wordlist ist freiwillig (CC0); der Name des Betreuers steht so im Repository. Offen: Das empfohlene Zitat der Leipzig Corpora Collection ist aus dem Gedächtnis geschrieben und vor der Veröffentlichung an der Quelle gegenzulesen.

## In der Android-App

| Zutat | Zweck | Lizenz |
|---|---|---|
| Capacitor 8 (`@capacitor/core`, `android`, `app`, `haptics`, `preferences`, `share`), Drifty Co. | App-Rahmen | MIT (Datei `LICENSE` in den Paketen gelesen) |
| AndroidX, Kotlin, Apache Cordova, Guava, JSpecify | Kommen über Capacitor in die APK | Apache License 2.0 (allgemein bekannt, nicht einzeln an der Quelle nachgelesen) |

## Im Ausbau mit Konto (seit 9. Dezember 2026)

| Zutat | Zweck | Lizenz |
|---|---|---|
| cloudstand 0.1.0 (`src/fremd/cloudstand.js`, nicht im Repo) | Eigener Baustein von Morry Studios für Anmeldung und Cloud-Spielstand | Eigenes Werk |
| Firebase JavaScript SDK 12 (im Bündel cloudstand enthalten) | Anmeldung und Firestore im Web-Teil | Apache-2.0 (Angabe im Paket `firebase`) |
| `@capacitor-firebase/authentication` 8 (Capawesome) | Anmeldung mit Google auf Android | Apache-2.0 (Angabe im Paket) |
| Firebase Android SDK (`firebase-auth` und Zubehör) | Kommt über das Plugin in die APK | Apache License 2.0 (allgemein bekannt, nicht einzeln nachgelesen) |
| Google Play services (`play-services-auth`, `-base`, `-basement`, `-tasks`, `-fido`), Google Identity (`googleid`) | Anmeldung mit Google | Android Software Development Kit License (nicht an der Quelle nachgelesen; vor der Veröffentlichung prüfen) |

Kein Werbe-SDK, kein Play Billing, keine Analyse: nachgewiesen mit `npm run pruefe-apk`.

## Nur beim Entwickeln

| Zutat | Zweck | Lizenz |
|---|---|---|
| Node.js | Tests und Werkzeuge | MIT |
| Vite | Bau der Web-Fassung | MIT |
| `@capacitor/cli`, `@capacitor/assets` | Android-Projekt, Symbole | MIT |
| sharp | Zeichnet Symbol und Startbild (`werkzeuge/symbole.mjs`) | Apache-2.0 |

App-Symbol und Startbild sind ein eigener Entwurf (`werkzeuge/symbole.mjs`), ohne fremde Vorlagen. Die Buchstaben darin setzt die Systemschrift des Rechners, auf dem das Werkzeug läuft (hier Arial Black von Windows); ausgeliefert wird nur das fertige Bild.

## Stimmungsbilder

Die Rohbilder liegen in `bilder/roh/`, die aufbereiteten Fassungen (1080 × 2400, in der Mitte leicht abgedunkelt, WebP) in `public/bilder/` (`node werkzeuge/bilder.mjs`).

| Datei | Herkunft | Beschreibung für den Bildgenerator |
|---|---|---|
| `menue.webp` | KI-Bild, am 9. Dezember 2026 um 12:07 in `bilder/roh/` abgelegt | Soft painterly evening sky, warm amber and deep orange fading to dark plum at the top, gentle glowing clouds near the horizon at the bottom, calm dark upper center, dreamy, smooth brush texture, no objects, no text, no letters, no people, vertical composition |
| `paket-1.webp` | wie oben | Soft painterly landscape, golden wheat field at dusk under a warm amber sky, low sun at the bottom left, simple shapes, hazy, calm dark sky filling the upper two thirds, no buildings, no text, no letters, no people, vertical composition |
| `paket-2.webp` | wie oben | Soft painterly landscape, calm lake at sunset with distant dark hills, warm orange reflection on the water at the bottom, deep dusky sky filling the upper two thirds, simple shapes, hazy, no boats, no buildings, no text, no letters, no people, vertical composition |
| `paket-3.webp`, `paket-4.webp` | Noch nicht geliefert; bis dahin vertreten durch `paket-1` und `paket-2` | Herbstwald und Weinberg, siehe `konzepte/05-gestaltung.md`, Abschnitt 5 |

**Herkunft bestätigt:** Moritz Neu hat die drei Bilder mit **FLUX.1 [schnell]** (Black Forest Labs, Apache-Lizenz 2.0, kommerzielle Nutzung erlaubt) über den Hugging-Face-Space erzeugt und das am 9. Dezember 2026 bestätigt. Größe (768 × 1344) und Motive entsprechen der Vorgabe in `konzepte/05-gestaltung.md`, Abschnitt 5.

Fehlt ein Bild ganz, zeichnet `werkzeuge/bilder.mjs` einen Abendhimmel aus Code (eigenes Werk).
