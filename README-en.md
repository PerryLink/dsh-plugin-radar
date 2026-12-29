<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <strong>English</strong> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar: Discover, verify, and track the plugin ecosystem">
</p>

**Discover DeepSeek Harness plugins, explore compatibility records, and integrate ecosystem data into your tools.**

DSH Plugin Radar continuously collects plugin candidates, reconciles compatibility records, and publishes both a browsable catalog and machine-readable datasets. Use it to find plugins or feed the same data into your own marketplace, tooling, or community directory.

**[Browse Plugins](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Integrate Data](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Register a Plugin](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Choose Your Entry Point

| What you want to do | Where to start |
|---|---|
| Find the right plugin | [Radar Site](https://adamplatin123.github.io/dsh-plugin-radar/) for browsing, filtering, curated highlights, and starter packs |
| Explore highlights and packs | [Curated Highlights & Packs](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), hand-curated by maintainers |
| Read full records on GitHub | [Full Catalog](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) and [Category Catalog](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Integrate compatibility data | [Data API & Semantics](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Submit a plugin or fix a record | [Community Registry](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) and [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Understand or maintain Radar | [Public Engine](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) and [Architecture Guide](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## Data Status

<!-- AUTO:summary:START -->

Snapshot: `20261105T070000Z` · Timestamp: 2026-11-05 15:00:02 UTC+8. This summary is automatically generated from the aggregated output of merged snapshots.

| Located, repository-deduplicated catalog | Count |
|---|---:|
| Total records | 13,663 |
| Compatible (`compatible`) | 8,636 |
| Incompatible (`incompatible`) | 3,479 |
| Pending (`pending`) | 1,482 |
| Untested (`untested`) | 66 |

The four buckets sum to the total catalog count. Monitoring counts such as disappeared repositories or ambiguous locations are tracked separately in the [Data Status Endpoint](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json). Per-record version-level test evidence is not yet fully published.

<!-- AUTO:summary:END -->

## How to Read Compatibility Records

The public catalog merges multiple historical test runs; verdicts are filtering signals and should always be read alongside each plugin's own installation guide and current release.

| Status | How to interpret it |
|---|---|
| Compatible | Merged records contain a runtime-level working verdict; check corresponding test evidence for specific versions and conditions |
| Incompatible | Merged records contain a runtime-level failure verdict; may change after author updates or environment changes |
| Pending | No conclusive verdict yet; may involve test environment issues or conflicting records |
| Untested | No runtime-level test coverage yet |

The public flat catalog does not yet expose the complete plugin commit, tested version, timestamp, and logs for every record. Global version pointers cannot substitute for per-record evidence, and a historical "compatible" verdict does not imply verification against the latest DSH release.

Always read the original repository's installation, permission, and uninstall instructions first, perform a minimal functional check in a test environment, and keep a rollback path ready. A runtime-level verdict is not a full functional, performance, or security audit.

## How It Works

Radar feeds production test records, historical baselines, and community registrations into a single canonical aggregation model, then derives catalogs, JSON APIs, and the web site. Hand-curated highlights, packs, and enriched metadata supplement the display; community-registered entries without test coverage enter the catalog as "untested".

```mermaid
flowchart TB
    subgraph Production["Production Pipeline · Org Repo Publishes Snapshots"]
        direction LR
        Discover["Discover Plugin Candidates<br/>GitHub + npm"]
        Test["Isolated Install & Verify<br/>Test Engine Closed-Source"]
        Snapshot["Per-Run Verdict Snapshots"]
        Discover --> Test --> Snapshot
    end

        History["Mirrored Snapshots<br/>Historical Baseline"]
        Register["Community PR Registry"]
        Identity["Repo Mapping & Resolution<br/>Renames · Link Audit<br/>Star Refresh"]
        Canonical["Public Aggregation Engine<br/>Normalize · Deduplicate<br/>Conflict Arbitration"]
        History --> Canonical
        Register -->|"Uncovered entries marked untested"| Canonical
        Identity --> Canonical

        Catalog["Markdown Catalog<br/>Full List<br/>Category Breakdown"]
        Export["Public JSON<br/>4-Bucket Stats<br/>Per-Record Reconciliation"]
        Curated["Display Enrichment<br/>Highlights · Packs<br/>Repo Metadata"]
        Bake["Site Data Baking<br/>Full Details<br/>Default Compatible Filter"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Sync Snapshots: Org Repo → This Repo"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Categories & Monitoring Status"| Bake
    Catalog --> Readers["Plugin Users<br/>Contributors"]
    Bake -->|"Pages Site"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Plugin Marketplaces<br/>Downstream Tools"]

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

The discovery, aggregation, rendering, and distribution engines are open source. The production runtime-level test engine is not yet open-sourced, so full test reproduction still relies on production infrastructure.

Current two-repo split: the [Org Pipeline Repo](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) produces snapshots, while [this repository](https://github.com/AdamPlatin123/dsh-plugin-radar) hosts the community registry, public engine, data mirrors, and website.

Further reading: [Overview & Roadmap](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Architecture](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Data Contracts](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Integrating Ecosystem Data

Public static JSON endpoints require no API keys; downstream caching is recommended, and availability depends on GitHub hosting.

- [Data Status: snapshot pointer and summary counts](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Plugin Details: repository, verdict, stars, and description](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

For continuous integration, we recommend:

- **Centralized caching**: Refresh in the background starting at every 15 minutes with random jitter; use conditional requests with HTTP `ETag` when available to avoid redundant downloads.
- **Bounded retries**: Set timeouts and use exponential backoff for transient network errors, rate limits, or server errors (up to 3 attempts recommended); honor `Retry-After` headers when returned.
- **Keep last-known-good data**: Replace the cache only after validating new data; on refresh failure, keep serving the last successful payload while surfacing data freshness and refresh status.
- **Scale via your own cache**: High-volume consumers should serve user traffic from their own cache or mirror.

The snippet below demonstrates a single fetch with timeout; production consumers should add the caching and fallback policies above.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Check the lightweight status endpoint first to detect updates; validate the full detail payload independently rather than assuming an unchanged snapshot ID means identical bytes. When cross-file consistency is required, pin both status and detail fetches to the same full Git commit SHA and reconcile counts across buckets. Mirrors may lag, so verify data dates when switching sources.

These practices reduce redundant requests and cushion brief outages, though they cannot defend against all attack classes. The Radar site bundles its data at build time, so temporary unavailability of raw JSON endpoints typically does not disrupt deployed browsing.

See the [Full API Documentation](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) for schemas, caching, fallbacks, and attribution guidance.

## Contributing & Maintenance

- **Register a plugin**: Add the `dsh-plugin` topic to your public repository, or submit a PR to the [Community Registry](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md); manual registration complements automated discovery.
- **Correct a verdict**: Open an [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) with the repository URL, plugin version, DSH version, and reproducible logs.
- **Maintain the engine**: Start with the [Engine Guide](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md) for runtime setup and open-source scope.
- **Maintain the catalog or site**: Read the [Cataloging Rules](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), [Site Guide](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md), and [Runbook](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Community

[dshfind.com](https://dshfind.com) provides DSH learning guides, a plugin marketplace, and community resources.

Plugin authors, maintainers, and users are welcome to join "DSH-Plugins Community Group 3" (WeChat):

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="DSH-Plugins Community Group 3 WeChat QR code, updated 2026-10-16, valid until 2026-10-23"></a>

Updated **2026-10-16**. The image notes validity until **2026-10-23**; contact the group admin for a fresh QR code if expired. Click the image to view full size.

## License & Acknowledgments

Code and data are licensed under the [MIT License](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). When citing data, please credit DSH Plugin Radar along with the corresponding snapshot ID.

This is a community project with no official affiliation with DeepSeek; records and highlights do not constitute official endorsement. Thank you to all plugin authors, contributors, and the DSH community.

Special thanks to everyone who participated in the DSH closed beta and shared feedback, hands-on plugin testing, and bug reports.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="DSH closed beta members group photo (partial list)">
</p>

*DSH closed beta members group photo · Includes only a subset of beta participants and is not a complete contributor list.*

If you would like to add public attribution or update acknowledgments, please let us know via an [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) or PR.
