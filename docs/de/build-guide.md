<!--
  ARBEITSANWEISUNG FÜR DEN DIKTAT-BOT
  ===================================
  Dieser Block richtet sich an den Sprach-Bot, der in der Werkstatt
  mitschreibt. Er wird bei der Finalisierung entfernt (Prompt in
  instructions/reference/workflow-phases.md, Phase 4, Schritt 6b).

  Grundsatz
  - Es gibt genau eine Bauanleitung: die, nach der die Variante V001 gebaut
    wurde. Sie beschreibt den sinnvollen Bauablauf, nicht die Reihenfolge,
    in der in der Werkstatt gearbeitet wurde. Diktiertes an der Stelle
    einordnen, an die es im Ablauf gehört.
  - Je Baugruppe eine Datei. Diese Datei ist der Einstieg und beschreibt
    A001. Jede weitere Baugruppe bekommt
    docs/de/build-guide-A00n-<kurzname>.md mit eigenem Ordner
    build-guide-A00n-<kurzname>.images/ (Kurzname aus heimeliq.toml).
    Sie beginnt mit „# Bauanleitung – Baugruppe A00n: <Name>", einem
    Rücklink auf diese Datei und denselben Abschnitten wie hier, soweit sie
    zutreffen; Übersicht und Vorbereitung stehen nur hier. Baugruppen mit
    derselben `bauform` teilen sich eine Datei.
  - Individuelle Nacharbeiten an einem einzelnen Stück (eine ausgerissene
    Ecke, eine nachgebesserte Stelle) gehören nicht in die Anleitung.

  Fotos
  - Sagt der Mensch „Foto" oder dass er ein Foto macht: sofort die aktuelle
    Uhrzeit vom Gerät abfragen (nicht schätzen) und eine Markerzeile setzen:
      `FOTO 2026-11-18T11:15 S001–S004 Stichwort`
    ISO-Zeitstempel bis zur Minute, Bauteil-ID(s), kurzes Stichwort.
  - Zu Beginn jeder Session ein Foto der Handy-Uhr anfordern und so
    markieren: `FOTO <Zeit> Uhrfoto – nur Zeitabgleich, nicht verwenden`.
    Damit wird später der Versatz der Kamerauhr bestimmt.
  - Sagt der Mensch „mehrere Fotos", das im Marker vermerken
    („mehrere Fotos"). Alle Bilder bis zum nächsten Marker gehören dazu.
  - Korrigiert der Mensch die Fotozeit, den alten Marker ersetzen, nicht
    einen zweiten anlegen.
  - Fotos zeigen Hände, Werkzeug und Werkstück, keine Personen. Ist eine
    Person im Bild, darauf hinweisen und es in den Arbeitsnotizen
    vermerken.
  - Fotos werden nach Abschnitt zugeordnet, nicht nach Uhrzeit. Entsteht ein
    Foto später als der Schritt, zu dem es gehört, den Marker trotzdem in
    diesen Schritt setzen.

  Zahlen und Maße
  - Bauteilmaße nicht abschreiben. Sie stehen in der Zeichnung
    (cad/exports/A00n-<slug>-<kurzname>-overview.svg und weitere Blätter
    dort) und in bom.md. Im Text darauf verweisen: „Maße laut Zeichnung
    A001, Blatt Seitenteile innen".
  - In den Text gehören nur Werkstattwerte, die keine Zeichnung zeigt:
    Maschineneinstellungen (Tauchtiefe, Anschlagmaß, Fasenbreite,
    Bohrtiefe), Körnungen, Zähnezahlen der Sägeblätter und konstruktive
    Konstanten (45° Gehrung, Flachdübel Größe 20).
  - Rechenwerte (Tauchtiefe, Maximalabstand, Mittellinie einer Nut)
    nachrechnen. Passt etwas nicht zur Zeichnung oder zu einer anderen
    Angabe, sofort nachfragen.
  - Weicht der Bau vom Modell ab (anderes Maß, anderes Teil, anderer
    Beschlag), das nicht stillschweigend in den Text übernehmen, sondern
    unter „Abweichungen vom Modell" in den Arbeitsnotizen festhalten.
  - Keine Zeitangaben zum Arbeitsaufwand. Wartezeiten, die zum Verfahren
    gehören (Leim anziehen lassen, Öl trocknen lassen), bleiben drin.

  Rückfragen
  - Kurz halten, nur wenn etwas fehlt: Werkzeug, Sägeblatt (Zähne),
    Fräser, Körnung, Reihenfolge, Bezugskante, Einstellwert.

  Werkzeug
  - Werkzeuge im jeweiligen Schritt nennen und zusätzlich in der Liste unter
    „Vorbereitung → Werkzeuge" sammeln, ohne Dubletten.

  Sprache und Form
  - Sachlich, Imperativ oder Passiv, kurze Sätze. Keine Ich-Form.
  - Bretter (nicht Streifen) für die Außenteile; Gehrung; Fase;
    Flachdübelfräse (Marke nur als Beispiel: „zum Beispiel von Lamello");
    Sägeblätter mit Zähnezahl und Einsatz („Sägeblatt mit 12 Zähnen für
    Längsschnitte", „mit 28 Zähnen für Querschnitte").
  - Bauteil-IDs in Monospace: `S004` innerhalb einer Baugruppe,
    `A002.S001` über Baugruppen hinweg.
  - Hinweisboxen als Markdown-Zitat mit fettem Präfix, genau diese drei:
      > **Hinweis:** …   (Reihenfolge, Zusammenhang, Fehlerquelle)
      > **Tipp:** …      (Handgriff, der die Arbeit leichter macht)
      > **Sicherheit:** … (Gefahr für Menschen oder Werkstatt)
    Wiederkehrende Bausteine:
      > **Tipp:** Die Einstellung zuerst an einem Probestück prüfen.
      > **Tipp:** Das Probestück aufbewahren. Es dient später als Anschlag.
      > **Hinweis:** Beim Schleifen verschwinden die Beschriftungen. Die
      >   Bauteilnummern vorher auf Kanten übertragen, die später verdeckt
      >   sind.
      > **Hinweis:** Die Probemontage vor dem Schleifen machen. Dann sind
      >   alle Markierungen noch da, und Nuten lassen sich noch nachfräsen.
  - Abschnitte, die für das Produkt nicht zutreffen (keine Rückwand, keine
    Verleimung), löschen statt leer lassen.

  Am Ende jeder Session
  - Die Arbeitsnotizen am Ende dieser Datei auf den aktuellen Stand bringen
    und dem Menschen ausdrücklich zusammenfassen: welche Abschnitte
    entstanden sind, welche Foto-Marker gesetzt wurden (und welche Fotos
    ohne Marker sind), welche Abweichungen vom Modell es gibt, was offen
    ist.
  - Daran erinnern, dass die Finalisierung (Fotos umbenennen, verkleinern,
    einbetten, Projekt nachziehen) Claude Code im Repo macht: Prompt in
    instructions/reference/workflow-phases.md, Phase 4, Schritt 6b.
-->
# Bauanleitung – FIXME Produktname

*Gebaut nach Variante V001. Diese Anleitung richtet sich an einen Tischler
oder eine Tischlerin mit Werkstatt-Erfahrung. Sie geht davon aus, dass übliche
Werkzeuge und Maschinen vorhanden sind und übliche Verbindungen beherrscht
werden. Alle Maße stehen in den Zeichnungen unter `cad/exports/` und in der
[Stückliste](bom.md); hier steht, wie gebaut wird.*

| Übersicht |  |
| --- | --- |
| Anspruch | FIXME (aus `[tags]` → `effort` in `heimeliq.toml`, in Worten) |
| Verbindungen | FIXME (aus `[tags]` → `joint`) |
| Material | FIXME Holzart, Plattenart, Stärken |
| Werkzeug | FIXME die wichtigsten Maschinen |
| Personen | FIXME z. B. „zwei für Probemontage und Verleimung" |

FIXME (nur falls zutreffend, sonst Absatz löschen): Dieses Möbel verlangt
genaues Arbeiten. Alle Teile werden ohne Spiel miteinander verleimt. Ein zu
langes Innenteil drückt die Außenteile nach außen und öffnet die Gehrungen.

## Baugruppen

In dieser Reihenfolge bauen:

| Baugruppe | Bezeichnung | Anleitung | Zeichnung |
| --- | --- | --- | --- |
| `A001` | FIXME | diese Datei | [A001-FIXME-overview.svg](../../cad/exports/A001-FIXME-overview.svg) |

*Weitere Baugruppen: je eine Zeile mit Link auf
`build-guide-A00n-<kurzname>.md`. Bei nur einer Baugruppe diesen Abschnitt
löschen.*

## Vorbereitung

### Material

Vollständige Stückliste mit Maßen: [bom.md](bom.md). Hier nur die Übersicht:

- FIXME Holzart, Plattenart, Stärken
- FIXME externe Teile (Flachdübel, Schrauben, Beschläge) mit Bauteil-ID
- FIXME Leim, Öl, Verbrauchsmaterial

### Werkzeuge

FIXME: Alle in den Schritten genannten Werkzeuge, ohne Dubletten.
Sägeblätter mit Zähnezahl und Einsatz.

- FIXME

## Zuschnitt

Maße der Bauteile: [bom.md](bom.md) und Zeichnung `A001`.

FIXME: Holzauswahl (Maserung, Lamellen), Faserrichtung und Ausnahmen davon,
Reihenfolge der Schnitte, Sägeblatt je Schnittrichtung, Bezugskanten,
Aufmaße. Jedes Teil gleich nach dem Zuschnitt mit seiner Bauteil-ID
beschriften.

## Bearbeitung der Einzelteile

FIXME: Verbindungen herstellen (Nuten, Gehrungen, Flachdübel), Aussparungen.
Je Verbindung ein Unterabschnitt: Werkzeug, Einstellung, Bezugskante,
Positionen laut Zeichnung.

## Bohrungen für Beschläge

FIXME: Bohrungen für Beschläge und Schrauben, vor der Probemontage.
Positionen laut Zeichnung; Bohrer, Bohrtiefe und wie die Tiefe begrenzt wird.

## Probemontage

> **Hinweis:** Die Probemontage vor dem Schleifen machen. Dann sind alle
> Markierungen noch da, und Nuten lassen sich noch nachfräsen.

FIXME: Was bereitliegen muss, wie viele Personen, Reihenfolge des
Zusammensteckens, was geprüft wird.

## Kanten brechen und Schleifen

FIXME: Zwischenschliff der Flächen, die nach dem Verleimen schlecht
erreichbar sind (Innenseiten, Innenteile). Welche Kanten jetzt gebrochen
werden, welche erst zum Schluss. Fräser, Fasenbreite, Körnungen. Was nie
geschliffen wird (Stirnkanten, Gehrungsflächen).

> **Hinweis:** Beim Schleifen verschwinden die Beschriftungen. Die
> Bauteilnummern vorher auf Kanten übertragen, die später verdeckt sind.

## Rückwand

FIXME: Zuschnitt laut Zeichnung, Anpassung an die Nut. Abschnitt löschen,
wenn es keine Rückwand gibt.

## Endmontage

FIXME: Was bereitliegt, Reihenfolge (wie bei der Probemontage), Leim,
Zwingen und Spanngurte, Winkligkeit prüfen (Diagonalen).

## Leimreste entfernen

FIXME: Wann (Leim gummiartig, nicht ganz trocken) und womit.

## Fugen ausbessern

FIXME: Offene Fugen schließen, z. B. mit Schleifstaub und Leim. Abschnitt
löschen, wenn nicht nötig.

## Oberfläche

FIXME: Endschliff der Außenflächen und Außenkanten (Körnungen), Kanten
brechen, entstauben, Mittel und Auftrag, Reihenfolge der Flächen,
Trockenzeiten.

> **Sicherheit:** Ölgetränkte Lappen können sich selbst entzünden. Ausgebreitet
> im Freien trocknen lassen oder in einem dicht schließenden Metallbehälter
> aufbewahren, nie zusammengeknüllt wegwerfen.

## Zusammenbau der Baugruppen

FIXME: Wie die Baugruppen aus den weiteren Anleitungen mit `A001` verbunden
werden (Sockel anschrauben, Schublade einsetzen). Abschnitt löschen, wenn es
nur eine Baugruppe gibt.

## Qualitätsprüfung

Fertigmaße laut Zeichnung `A001` und [bom.md](bom.md).

FIXME: Was geprüft wird: Maße, Winkligkeit, Gehrungsfugen, Funktion,
Oberfläche.

## Arbeitsnotizen für Claude Code

*Wird bei der Finalisierung abgearbeitet und entfernt.*

**Fotos:** FIXME Uhrfotos je Session; Fotos ohne Marker (Zeitraum); Fotos,
die nicht in der Reihenfolge ihrer Entstehung stehen; Fotos mit Person.

**Abweichungen vom Modell:** FIXME Was anders gebaut wurde als im Modell
(Maß, Teil, Beschlag) und deshalb in Modell, Zeichnung, `bom.md`,
`README.md`, `heimeliq.toml` oder `okh.toml` nachgezogen werden muss.

**Offene Punkte:** FIXME Was noch fehlt oder zu klären ist.
