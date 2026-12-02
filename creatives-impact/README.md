# Creatives „Impact" – die auffällige Variante

Zweiter Satz neben `../creatives/`. Gleiche Stellen, gleiche Formate, andere
Bildsprache: editorial statt Standard-Stellenanzeige.

Gedacht zum **Gegentesten**: `creatives/` ist der zurückhaltende, dieser hier
der markantere Satz. Beide gegeneinander laufen lassen und nach Kosten pro
qualifizierter Bewerbung entscheiden.

## Woher die Wirkung kommt

Nicht aus Farbe – aus **Schriftgröße, Kontrast und Weißraum**:

* Headline deutlich größer als üblich, eng gesetzt, Zeilenabstand unter 1.
* Daneben sehr kleine, weit laufende Versalien als Label. Der Größensprung
  zwischen beiden erzeugt den Blickfang.
* Haarlinien statt Farbflächen, großzügige Ränder.
* Foto kinematisch abgestimmt: leicht entsättigt, kühle Tiefen, Vignette –
  statt eines flachen Farbschleiers.
* Fakten als präzise Spec-Zeile, nicht als Preisschild.

**Palette:** Anthrazit `#080d13` / `#0e1620`, Weiß, Stahlgrau `#9fb6c9` für
Labels. Das Logo-Navy `#07416b` steckt nur noch im Bildgrading. Kein
Signalton – eine frühere Fassung mit Signalgelb wirkte wie ein
Discounter-Prospekt und wurde verworfen.

Das Logo bleibt unverändert und wird überall in der weißen Originalversion
eingesetzt.

## Die drei Konzepte

| Datei | Grund | Layout |
|---|---|---|
| `impact-01-ueberstunden-*` | „Überstunden? Ausbezahlt. Jeden Monat." | Vollbild-Foto, große Aussage unten, Spec-Zeile |
| `impact-02-samstag-*` | „Samstag ist freiwillig." (30 % Zuschlag, keine Nachtschicht) | senkrechter Schnitt, Foto als Spalte, Text als Datenblatt |
| `impact-03-gruende-*` | „Warum wechseln?" – 13. / 0 Nachtschichten / 30 % / 120 € | Kennzahlen-Tabelle, Foto nur als schmales Band |

**Jede Headline nennt einen konkreten Grund zu wechseln, keinen Firmenslogan.**
Bewusst gewählt sind die Punkte aus der Stellenanzeige, die sich vom
Branchenüblichen abheben: dass Überstunden monatlich ausbezahlt statt
abgefeiert werden, dass Samstagsarbeit freiwillig ist, und dass es keine
Nachtschicht gibt. 13. Gehalt, 30 Tage Urlaub und Gleitzeittage sind in der
Branche Standard und taugen allein nicht als Wechselgrund – sie stehen
deshalb nur noch in der zweiten Reihe.

Je Stelle 15 Dateien: 3 Konzepte × 5 Platzierungsformate.
**45 Creatives gesamt**, Ordner wie beim anderen Satz
(`serienfertigung/`, `einzelteilfertigung/`, `beide-stellen/`).

Formate und Platzierungszuordnung: identisch zu `../creatives/README.md`
(`-4x5`, `-1x1`, `-9x16`, `-191x1`, `-3x4`). Auch hier im Ads Manager je
Platzierung die passende Datei hochladen, sonst schneidet Meta selbst zu.

## Automatisch geprüft beim Rendern

Der Generator bricht ab, wenn eine dieser Regeln verletzt wird:

* Alle Elemente liegen vollständig im Bild, kein Text läuft über seine Box hinaus.
* Zu breite Headlines werden automatisch verkleinert.
* Das Logo-Seitenverhältnis weicht um höchstens 1 % ab.
* Logo und Label haben mindestens 16 px Abstand.
* Im 9:16 liegt jedes Element in der Story-Sicherheitszone (oben 250 px, unten 336 px).

Alle 45 Creatives sind in allen Punkten grün.

## Werbetexte

Die drei Textvarianten je Stelle aus dem Chatverlauf passen unverändert weiter:
Sie nehmen keinen Bezug auf Bildinhalte und lassen sich mit jedem Creative aus
beiden Sätzen kombinieren.
