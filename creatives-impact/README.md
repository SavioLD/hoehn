# Creatives „Impact" – auffällige Variante

Zweiter, bewusst lauterer Satz neben `../creatives/`. Gleiche Stellen, gleiche
Formate, komplett andere Bildsprache: flächige Plakat-Layouts statt „Foto mit
dunklem Verlauf", dazu ein Signalfarb-Akzent für den Scroll-Stopp.

Gedacht zum **Gegentesten**: `creatives/` ist die ruhige, `creatives-impact/`
die laute Variante. Beide gegeneinander laufen lassen und nach Kosten pro
qualifizierter Bewerbung entscheiden.

## Farbe

| | |
|---|---|
| Navy `#07416b` / `#0b1720` | aus dem Logo, bleibt die Basis |
| **Signalgelb `#ffc400`** | **neu** – Akzent für Zahl, Band, Flächen und Button |

Navy plus Warngelb ist die klassische Industriepalette: maximaler Kontrast im
Feed, ohne dass es nach Consumer-Werbung aussieht. Das Gelb steckt **nicht**
im Logo – es ist eine bewusste Erweiterung. Umstellen ist eine Zeile im
Generator (`AKZENT`), zum Beispiel auf das Hellblau `#9ecbe8` des ruhigen
Satzes.

Das Logo selbst bleibt unverändert und wird in allen Layouts in der weißen
Originalversion eingesetzt.

## Die drei Konzepte

| Datei | Konzept | Layout |
|---|---|---|
| `impact-01-zahl-*` | „13. Gehalt." – die Zahl als Blickfang | Navy-Fläche, riesige gelbe Zahl, Fotostreifen unten |
| `impact-02-drehauf-*` | „Dreh auf." – Handwerksstolz, Wortspiel aufs Drehen | Foto mit gelbem Diagonalband |
| `impact-03-koennen-*` | „Kein Lebenslauf. Nur Können." – Hürde weg | harter Split, gelbe Fläche mit Navy-Typo |

Je Stelle 15 Dateien: 3 Konzepte × 5 Platzierungsformate.
**45 Creatives gesamt**, Ordner wie beim ruhigen Satz
(`serienfertigung/`, `einzelteilfertigung/`, `beide-stellen/`).

Formate und Platzierungszuordnung: identisch zu `../creatives/README.md`
(`-4x5`, `-1x1`, `-9x16`, `-191x1`, `-3x4`). Auch hier gilt: im Ads Manager je
Platzierung die passende Datei hochladen, sonst schneidet Meta selbst zu.

## Automatisch geprüft beim Rendern

Der Generator bricht ab, wenn eine dieser Regeln verletzt wird:

* Logo, Eyebrow, Headline, Subline, Jobzeile und Button liegen vollständig im Bild.
* Kein Text läuft über seine Box hinaus; zu breite Headlines werden automatisch verkleinert.
* Das Logo-Seitenverhältnis weicht um höchstens 1 % ab.
* Logo und Eyebrow haben mindestens 16 px Abstand.
* Im 9:16 liegt **jedes** Element in der Story-Sicherheitszone (oben 250 px, unten 336 px gehören der Meta-Oberfläche).

Alle 45 Creatives sind in allen fünf Punkten grün.

## Werbetexte

Die drei Textvarianten je Stelle aus dem Chatverlauf passen unverändert weiter:
Sie nehmen keinen Bezug auf Bildinhalte und lassen sich mit jedem Creative aus
beiden Sätzen kombinieren.
