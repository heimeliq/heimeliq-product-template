# FIXME Produktname

> FIXME ein- bis zweisätzige Beschreibung – was ist es, was macht es besonders.

[![Lizenz: CERN-OHL-W-2.0](https://img.shields.io/badge/Lizenz-CERN--OHL--W--2.0-blue)](LICENSE)
[![heimeliq](https://img.shields.io/badge/heimeliq-FIXME--serie-green)](https://heimeliq.de/produkte/FIXME-serie)
[![Status](https://img.shields.io/badge/Status-FIXME--status-orange)](#)

![Hauptbild](media/hero.jpg)

---

## Überblick

FIXME 2–4 Sätze: Welcher Typ, welche Serie? Welche Konstruktion? Welches Material? Für wen ist es gedacht?

Vollständige Hintergrundgeschichte und Materialherkunft: siehe [docs/de/story.md](docs/de/story.md).

---

## Typ und Serie

Dieses Produkt ist ein **FIXME Typ** und gehört zur Serie **FIXME Serie**.

FIXME 2–4 Sätze zur Serie: welche Formensprache, welches Verbindungsprinzip, was die Produkte dieser Serie verbindet.

Maschinenlesbar in [heimeliq.toml](heimeliq.toml) unter `type`, `theme` und `[series]`. Die konstruktiven Werte der Serie liegen zentral im Instructions-Repo unter `series/FIXME-serie/`.

---

## Gesamtmaße

*Maße der Referenzvariante (`[variants]` → `reference` in [heimeliq.toml](heimeliq.toml)). Baut das Produkt in mehreren Größen oder Innenaufteilungen, sind die weiteren Varianten dort unter `[[variants.option]]` gelistet.*

| Eigenschaft | Maß |
| --- | --- |
| Breite | FIXME mm |
| Tiefe | FIXME mm |
| Höhe | FIXME mm |
| Materialstärke Korpus | FIXME mm |
| Materialstärke Einbauten | FIXME mm |
| Materialstärke Rückwand | FIXME mm |
| Masse (gesamt) | FIXME kg |

Maschinenlesbar in [okh.toml](okh.toml) unter `outer-dimensions` und `mass`.

---

## Material

| Element | Material | Herkunft |
| --- | --- | --- |
| Korpus | FIXME Massivholz-Art | FIXME regional |
| Einbauten | FIXME | FIXME |
| Rückwand | FIXME Sperrholz | FIXME |
| Verbinder | FIXME (z. B. Lamellos, Dübel) | – |
| Oberfläche | FIXME (z. B. Hartwachs-Öl) | – |

**Was nicht verwendet wird**: keine Spanplatten, keine synthetischen Leime, keine übermäßige Oberflächenbehandlung. Konsequent regional und naturbelassen.

---

## Stückliste

Vollständige Stückliste: siehe [docs/de/bom.md](docs/de/bom.md).
Maschinenlesbar in [okh.toml](okh.toml) (`[[part]]`) und [heimeliq.toml](heimeliq.toml) (`[[external_parts]]`).

### Eigene Bauteile (Self)

*Maße als Zuschnitt: **L × B × S** (Länge × Breite × Stärke). Die Stärke (S) steht immer zuletzt – unabhängig von der Einbaulage –, damit gleich starke Bretter vergleichbar bleiben.*

| ID | Bezeichnung | Maße (L × B × S, mm) | Anzahl |
| --- | --- | --- | --- |
| S001 | FIXME | FIXME | FIXME |
| S002 | FIXME | FIXME | FIXME |

### Externe Teile

| ID | Bezeichnung | Norm / Hersteller | Anzahl |
| --- | --- | --- | --- |
| E001 | FIXME | FIXME | FIXME |

---

## Konstruktionsdetails

FIXME: Zentrale konstruktive Merkmale, in 3–6 Stichpunkten oder Tabellen.

### Verbindungen

- **FIXME**: z. B. Korpus mit Gehrung verbunden
- **FIXME**: z. B. Zwischenwände gedübelt
- **FIXME**: Rückwand in umlaufender Nut

### Nuten und Aussparungen

| Eigenschaft | Maß |
| --- | --- |
| FIXME | FIXME |

Bauanleitung Schritt für Schritt: siehe [docs/de/build-guide.md](docs/de/build-guide.md).

---

## Aufbau zu Hause

Wenn du das Produkt von heimeliq in fertiger Form bekommst, hilft dir [docs/de/assembly.md](docs/de/assembly.md) bei der Montage.

---

## Pflege

Siehe [docs/de/care.md](docs/de/care.md).

---

## Dateien

### 3D-Modelle und Zeichnungen

- **FreeCAD-Quelle**: [`cad/source/`](cad/source/) (Originaldatei, frei bearbeitbar)
- **STEP**: [`cad/exports/`](cad/exports/) (neutraler Austausch, mit jedem CAD-System öffenbar)
- **STL**: [`cad/exports/`](cad/exports/) (für 3D-Druck und Vorschau)
- **GLB**: [`cad/exports/`](cad/exports/) (Web-3D-Viewer)
- **Technische Zeichnungen**: [`cad/drawings/`](cad/drawings/) (PDF)

### Varianten

Die Baugruppen dieses Produkts sind in einer Variantendatei zusammengestellt. **V001** ist das Produkt, das diese README, die Stückliste und die Bauanleitung beschreiben. Weitere Varianten reifen hier, bevor sie vielleicht ein eigenes Produkt werden. Für sie gibt es weder Stückliste noch Bauanleitung.

| ID | Bezeichnung | Datei | Stand |
| --- | --- | --- | --- |
| V001 | FIXME | [`cad/source/`](cad/source/) `V001-FIXME-slug.FCStd` | dokumentiert |

<!-- V002 und höher hier ergänzen, mit Stand „in Reifung". Ohne weitere Varianten bleibt es bei der Zeile V001. -->

### Software

- **FreeCAD** – Open Source, kostenlos – <https://www.freecad.org/>
- **Version** verwendet: FIXME (z. B. 1.0.x)

---

## Versionierung

Aktuelle Version: siehe `version` in [heimeliq.toml](heimeliq.toml).
Versionshistorie: [CHANGELOG.md](changelog.md).

Versionsschritte folgen [Semantic Versioning](https://semver.org/lang/de/):

- **MAJOR** – Konstruktion grundlegend geändert.
- **MINOR** – Neue Option (z. B. weitere Holzart) oder zusätzliche Detailzeichnung.
- **PATCH** – Tippfehler in Anleitung, besseres Foto, Klarstellung.

---

## Kaufen

Dieses Produkt kann auch fertig gebaut bei heimeliq bestellt werden: <https://heimeliq.de/produkte/FIXME-slug>

---

## Open Source / Selber bauen

Du darfst dieses Produkt nach den Plänen in diesem Repository **selbst bauen oder bauen lassen**, **modifizieren** und **weitergeben**. Wenn du die Pläne, Änderungen daran oder danach gebaute Stücke weitergibst, müssen die Pläne samt deiner Änderungen unter derselben Lizenz (CERN-OHL-W-2.0) verfügbar sein. Damit bleibt das Wissen frei. Eigene Teile, die nur über eine dokumentierte Schnittstelle an dieses Produkt anschließen, darfst du unter eine andere Lizenz stellen.

Wenn du dieses Produkt gebaut hast – ob nach Original oder mit Änderungen – freue ich mich über ein Foto und eine Rückmeldung: FIXME@heimeliq.de.

---

## Lizenz

Dieses Produkt und seine Dokumentation stehen unter [CERN-OHL-W-2.0](LICENSE).

**Keine Gewährleistung für die Richtigkeit der Maße – vor dem Zuschnitt bitte nachmessen.**

---

## Verwandte Links

- heimeliq-Webseite: <https://heimeliq.de>
- Serie FIXME-serie: <https://heimeliq.de/produkte/FIXME-serie>
- Open Know-How Standard: <https://github.com/iop-alliance/OpenKnowHow>
- CERN Open Hardware Licence: <https://ohwr.org/cern_ohl_w_v2.txt>