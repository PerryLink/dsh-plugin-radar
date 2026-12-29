<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <strong>Deutsch</strong> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar: Plugin-Ökosystem entdecken, prüfen und verfolgen">
</p>

**DSH-Plugins entdecken, Kompatibilitätsdaten einsehen und Ökosystemdaten in eigene Tools integrieren.**

DSH Plugin Radar sammelt kontinuierlich Plugin-Kandidaten, führt Kompatibilitätsaufzeichnungen zusammen und veröffentlicht sowohl einen durchsuchbaren Katalog als auch maschinenlesbare Daten. Nutze es zur Plugin-Suche oder speise dieselben Daten in deinen eigenen Marktplatz, deine Tools oder Community-Listen ein.

**[Plugins durchsuchen](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Daten integrieren](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Plugin registrieren](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Wähle deinen Einstieg

| Was du vorhast | Wo du anfängst |
|---|---|
| Das passende Plugin finden | [Radar-Website](https://adamplatin123.github.io/dsh-plugin-radar/) zum Stöbern, Filtern sowie für Highlights und Pakete |
| Highlights und Pakete ansehen | [Kuratierte Highlights & Pakete](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), redaktionell gepflegt |
| Vollständige Einträge auf GitHub lesen | [Gesamtkatalog](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) und [Kategoriekatalog](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Kompatibilitätsdaten einbinden | [Daten-API & Semantik](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Plugin melden oder Eintrag korrigieren | [Community-Register](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) und [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Radar verstehen oder warten | [Öffentliche Engine](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) und [Architekturübersicht](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## Datenstatus

<!-- AUTO:summary:START -->

Snapshot: `20261105T070000Z` · Zeitstempel: 2026-11-05 15:00:02 UTC+8. Diese Zusammenfassung wird automatisch aus den aggregierten Ergebnissen zusammengeführter Snapshots erzeugt.

| Lokalisierter, nach Repository deduplizierter Katalog | Anzahl |
|---|---:|
| Gesamteinträge | 13,663 |
| Kompatibel | 8,636 |
| Inkompatibel | 3,479 |
| Ausstehend | 1,482 |
| Ungetestet | 66 |

Die vier Kategorien ergeben zusammen die Gesamtzahl des Katalogs. Monitoring-Zähler wie verschwundene Repositories oder mehrdeutige Zuordnungen werden separat im [Datenstatus-Endpunkt](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json) geführt. Detaillierte versionsbezogene Testnachweise pro Eintrag sind noch nicht vollständig veröffentlicht.

<!-- AUTO:summary:END -->

## Wie Kompatibilitätsdaten zu lesen sind

Der öffentliche Katalog führt mehrere historische Testläufe zusammen; Statuswerte sind Filtersignale und sollten stets zusammen mit der Installationsanleitung und aktuellen Version des jeweiligen Plugins gelesen werden.

| Status | Bedeutung |
|---|---|
| Kompatibel | Zusammengeführte Einträge enthalten ein positives Laufzeiturteil; konkrete Version und Bedingungen in den Testnachweisen prüfen |
| Inkompatibel | Zusammengeführte Einträge enthalten einen Laufzeitfehler; kann sich durch Updates der Autoren oder der Umgebung ändern |
| Ausstehend | Noch kein eindeutiges Urteil; möglicherweise Testumgebungsprobleme oder widersprüchliche Einträge |
| Ungetestet | Keine Testabdeckung auf Laufzeitebene |

Die öffentliche flache Liste liefert noch nicht für jeden Eintrag den vollständigen Plugin-Commit, die getestete Version, Zeitstempel und Logs. Globale Versionszeiger ersetzen diese Einzelnachweise nicht, und ein historisches „kompatibel“ bedeutet nicht, dass die neueste DSH-Version geprüft wurde.

Lies zuerst Installations-, Berechtigungs- und Deinstallationshinweise im Original-Repository, führe einen minimalen Funktionstest in einer Testumgebung durch und halte einen Rollback-Weg bereit. Ein Laufzeiturteil ersetzt kein vollständiges Funktions-, Performance- oder Sicherheitsaudit.

## Funktionsweise

Radar führt Produktionstestergebnisse, historische Baselines und Community-Einträge in einem einheitlichen Aggregationsmodell zusammen und leitet daraus Kataloge, JSON-APIs und die Website ab. Kuratierte Highlights, Pakete und angereicherte Metadaten ergänzen die Darstellung; ungetestete Community-Einträge erscheinen als „ungetestet“.

```mermaid
flowchart TB
    subgraph Production["Produktions-Pipeline · Org-Repo erzeugt Snapshots"]
        direction LR
        Discover["Kandidaten entdecken<br/>GitHub + npm"]
        Test["Isolierte Installation & Prüfung<br/>Test-Engine nicht Open Source"]
        Snapshot["Urteils-Snapshots je Lauf"]
        Discover --> Test --> Snapshot
    end

        History["Gespiegelte Snapshots<br/>Historische Baseline"]
        Register["Community-PR-Register"]
        Identity["Repo-Mapping & Auflösung<br/>Umbenennungen · Link-Audit<br/>Star-Aktualisierung"]
        Canonical["Öffentliche Aggregations-Engine<br/>Normalisierung · Deduplizierung<br/>Konfliktlösung"]
        History --> Canonical
        Register -->|"Unabgedeckte Einträge → ungetestet"| Canonical
        Identity --> Canonical

        Catalog["Markdown-Katalog<br/>Gesamtliste<br/>Kategorien"]
        Export["Öffentliches JSON<br/>4-Kategorien-Statistik<br/>Einzelabgleich"]
        Curated["Darstellungs-Anreicherung<br/>Highlights · Pakete<br/>Repo-Metadaten"]
        Bake["Website-Datenbau<br/>Volldetails<br/>Standardfilter kompatibel"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Sync: Org-Repo → Dieses Repo"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Kategorien & Monitoring"| Bake
    Catalog --> Readers["Plugin-Nutzer<br/>Mitwirkende"]
    Bake -->|"Pages-Website"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Plugin-Marktplätze<br/>Nachgelagerte Tools"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

Discovery-, Aggregations-, Rendering- und Distributions-Engine sind Open Source. Die produktive Laufzeit-Test-Engine ist noch nicht Open Source; eine vollständige Testreproduktion setzt weiterhin die Produktionsinfrastruktur voraus.

Aktuelle Aufteilung auf zwei Repositories: Das [Org-Pipeline-Repo](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) erstellt Snapshots, während [dieses Repository](https://github.com/AdamPlatin123/dsh-plugin-radar) das Community-Register, die öffentliche Engine, Daten-Mirrors und die Website bereitstellt.

Weiterführend: [Überblick & Roadmap](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Architektur](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Datenverträge](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Ökosystemdaten integrieren

Die öffentlichen statischen JSON-Endpunkte benötigen keinen API-Schlüssel; clientseitiges Caching wird empfohlen, und die Verfügbarkeit hängt vom GitHub-Hosting ab.

- [Datenstatus: Snapshot-Zeiger und Zähler](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Plugin-Details: Repository, Urteil, Sterne und Beschreibung](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

Für laufende Integrationen empfehlen wir:

- **Zentrales Caching**: Im Hintergrund frühestens alle 15 Minuten mit zufälligem Jitter aktualisieren; bedingte HTTP-Anfragen mit `ETag` nutzen.
- **Begrenzte Wiederholungen**: Timeouts setzen und bei temporären Netz-, Rate-Limit- oder Serverfehlern mit Backoff bis zu 3-mal wiederholen; `Retry-After` beachten.
- **Letzten gültigen Stand behalten**: Cache erst nach Validierung ersetzen; bei Fehlern den letzten gültigen Stand mit Datum und Aktualisierungsstatus weiter ausliefern.
- **Skalierung über eigenen Cache**: Bei höherem Traffic Nutzeranfragen aus dem eigenen Cache oder Mirror bedienen.

Das folgende Beispiel zeigt nur einen einzelnen Abruf mit Timeout; produktive Integrationen sollten die genannten Cache- und Fallback-Strategien ergänzen.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Prüfe zuerst den kleinen Status-Endpunkt auf Updates; validiere die Detaildatei unabhängig, statt allein aus einer unveränderten Snapshot-ID auf identische Bytes zu schließen. Für dateiübergreifende Konsistenz beide Dateien an denselben vollständigen Git-Commit-SHA pinnen und die Summen abgleichen. Mirrors können verzögert sein – beim Quellenwechsel das Datendatum prüfen.

Diese Maßnahmen reduzieren unnötige Abrufe und federn kurze Störungen ab, schützen aber nicht gegen alle Angriffsarten. Da die Website-Daten zur Build-Zeit eingebettet werden, beeinträchtigt ein vorübergehender Ausfall der öffentlichen JSON-Dateien das Durchsuchen der bereitgestellten Website meist nicht.

Felder, Caching, Fallback und Quellenangabe stehen in der [vollständigen API-Dokumentation](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md).

## Mitwirken & Wartung

- **Plugin registrieren**: Füge deinem öffentlichen Repository das Topic `dsh-plugin` hinzu oder reiche einen PR beim [Community-Register](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) ein.
- **Urteil korrigieren**: Eröffne ein [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) mit Repository-URL, Plugin-Version, DSH-Version und reproduzierbaren Logs.
- **Engine warten**: Siehe [Engine-Leitfaden](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md).
- **Katalog oder Website warten**: Siehe [Katalogisierungsregeln](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), [Website-Leitfaden](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md) und [Runbook](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Community

[dshfind.com](https://dshfind.com) bietet DSH-Lernmaterialien, einen Plugin-Marktplatz und Community-Ressourcen.

Plugin-Autoren, Maintainer und Nutzer können der WeChat-Gruppe „DSH-Plugins Community Group 3“ beitreten:

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="WeChat-QR-Code der DSH-Plugins Community Group 3, aktualisiert am 2026-10-16, gültig bis 2026-10-23"></a>

Aktualisiert am **2026-10-16**. Laut Bild gültig bis **2026-10-23**; bei Ablauf bitte den Gruppenadministrator um einen neuen Code bitten. Zum Vergrößern auf das Bild klicken.

## Lizenz & Danksagung

Code und Daten stehen unter der [MIT-Lizenz](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). Bei Verwendung der Daten bitte DSH Plugin Radar und die zugehörige Snapshot-ID angeben.

Dies ist ein Community-Projekt ohne offizielle Verbindung zu DeepSeek; Einträge und Empfehlungen stellen keine offizielle Bestätigung dar. Vielen Dank an alle Plugin-Autoren, Mitwirkenden und die DSH-Community.

Besonderer Dank gilt allen Teilnehmenden der geschlossenen DSH-Beta für Feedback, Praxistests und Fehlerberichte.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="Gruppenfoto von Teilnehmenden der geschlossenen DSH-Beta (Auswahl)">
</p>

*Gruppenfoto der geschlossenen DSH-Beta · Zeigt nur einen Teil der Teilnehmenden und ist keine vollständige Liste der Mitwirkenden.*

Für Ergänzungen oder Korrekturen bei den Danksagungen eröffne bitte ein [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) oder einen PR.
