<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <strong>Français</strong> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar : découvrir, vérifier et suivre l'écosystème des plugins">
</p>

**Découvrez les plugins DSH, consultez les relevés de compatibilité et intégrez les données de l'écosystème dans vos outils.**

DSH Plugin Radar collecte en continu des plugins candidats, agrège les relevés de compatibilité et publie un catalogue consultable ainsi que des données lisibles par machine. Vous pouvez l'utiliser pour trouver des plugins ou alimenter votre propre marketplace, outil ou annuaire communautaire.

**[Parcourir les plugins](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Intégrer les données](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Enregistrer un plugin](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Choisissez votre point d'entrée

| Ce que vous voulez faire | Par où commencer |
|---|---|
| Trouver le bon plugin | Le [site Radar](https://adamplatin123.github.io/dsh-plugin-radar/) pour parcourir, filtrer, découvrir les sélections et les packs |
| Voir les sélections et packs | [Catalogue de sélections et packs](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), curaté manuellement |
| Lire les relevés complets sur GitHub | [Catalogue complet](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) et [catalogue par catégorie](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Intégrer les données de compatibilité | [API de données et sémantique](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Soumettre un plugin ou corriger un relevé | [Registre communautaire](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) et [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Comprendre ou maintenir Radar | [Moteur public](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) et [guide d'architecture](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## État des données

<!-- AUTO:summary:START -->

Instantané : `20261105T070000Z` · Horodatage : 2026-11-05 15:00:02 UTC+8. Ce résumé est généré automatiquement à partir des résultats agrégés des instantanés fusionnés.

| Catalogue localisé et dédupliqué par dépôt | Nombre |
|---|---:|
| Total des relevés | 13,663 |
| Compatibles | 8,636 |
| Incompatibles | 3,479 |
| En attente | 1,482 |
| Non testés | 66 |

La somme des quatre catégories correspond au total du catalogue. Les compteurs de suivi (dépôts disparus, localisations ambiguës) sont suivis séparément dans le [point de terminaison d'état](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json). Les preuves de test détaillées par version ne sont pas encore toutes publiées.

<!-- AUTO:summary:END -->

## Comment interpréter les relevés de compatibilité

Le catalogue public fusionne plusieurs cycles historiques ; les statuts sont des signaux de filtrage à croiser avec la documentation d'installation du plugin et sa version actuelle.

| Statut | Interprétation |
|---|---|
| Compatible | Les relevés fusionnés contiennent un verdict de fonctionnement à l'exécution ; vérifiez les preuves de test pour la version et les conditions exactes |
| Incompatible | Les relevés fusionnés contiennent un échec à l'exécution ; peut évoluer après une mise à jour de l'auteur ou de l'environnement |
| En attente | Aucun verdict définitif pour l'instant ; peut résulter d'un problème d'environnement de test ou de relevés contradictoires |
| Non testé | Aucune couverture de test à l'exécution |

Le catalogue plat public ne fournit pas encore pour chaque entrée le commit complet du plugin, la version testée, l'horodatage et les journaux. Les pointeurs de version globaux ne remplacent pas ces preuves individuelles, et un statut historique « compatible » ne signifie pas que le plugin est validé sur la dernière version de DSH.

Lisez d'abord les instructions d'installation, d'autorisations et de désinstallation du dépôt d'origine, effectuez une vérification minimale en environnement de test et gardez un plan de retour arrière. Un verdict d'exécution ne constitue pas un audit complet de fonctionnalités, de performances ou de sécurité.

## Fonctionnement

Radar combine les résultats de tests de production, les bases historiques et les enregistrements communautaires dans un modèle d'agrégation unique, puis en dérive les catalogues, les API JSON et le site web. Les sélections manuelles, packs et métadonnées enrichies complètent l'affichage ; les entrées communautaires sans couverture de test entrent comme « non testées ».

```mermaid
flowchart TB
    subgraph Production["Pipeline de production · Dépôt d'organisation"]
        direction LR
        Discover["Découverte des candidats<br/>GitHub + npm"]
        Test["Installation isolée et vérification<br/>Moteur de test fermé"]
        Snapshot["Instantanés par cycle"]
        Discover --> Test --> Snapshot
    end

        History["Instantanés miroirs<br/>Base historique"]
        Register["Registre PR communautaire"]
        Identity["Mapping et résolution<br/>Renommages · Audit de liens<br/>Actualisation des étoiles"]
        Canonical["Moteur d'agrégation public<br/>Normalisation · Déduplication<br/>Arbitrage des conflits"]
        History --> Canonical
        Register -->|"Entrées non couvertes : non testées"| Canonical
        Identity --> Canonical

        Catalog["Catalogue Markdown<br/>Liste complète<br/>Par catégorie"]
        Export["JSON public<br/>Stats 4 catégories<br/>Réconciliation ligne à ligne"]
        Curated["Enrichissement d'affichage<br/>Sélections · Packs<br/>Métadonnées"]
        Bake["Préparation du site<br/>Détails complets<br/>Filtre compatible par défaut"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Synchronisation : Org → Ce dépôt"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Catégories et suivi"| Bake
    Catalog --> Readers["Utilisateurs<br/>Contributeurs"]
    Bake -->|"Site Pages"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Marketplaces<br/>Outils aval"]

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

Les moteurs de découverte, d'agrégation, de rendu et de distribution sont open source. Le moteur de test d'exécution en production n'est pas encore open source ; la reproduction complète des tests dépend toujours de l'infrastructure de production.

Répartition actuelle des deux dépôts : le [dépôt pipeline d'organisation](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) produit les instantanés, tandis que [ce dépôt](https://github.com/AdamPlatin123/dsh-plugin-radar) héberge le registre communautaire, le moteur public, les miroirs de données et le site.

Pour aller plus loin : [Vue d'ensemble et feuille de route](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Architecture](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Contrats de données](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Intégrer les données de l'écosystème

Les points de terminaison JSON statiques publics ne nécessitent aucune clé API ; la mise en cache côté client est recommandée et la disponibilité dépend de l'hébergement GitHub.

- [État des données : pointeur d'instantané et statistiques](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Détails des plugins : dépôt, verdict, étoiles et description](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

Pour une intégration continue, nous recommandons :

- **Cache centralisé** : actualisez en arrière-plan à partir de toutes les 15 minutes avec une gigue aléatoire ; utilisez les requêtes conditionnelles HTTP `ETag` lorsque disponibles.
- **Nouvelles tentatives bornées** : définissez des délais d'expiration et un backoff exponentiel (jusqu'à 3 tentatives recommandées) ; respectez l'en-tête `Retry-After`.
- **Conservation des données valides** : ne remplacez le cache qu'après validation ; en cas d'échec, conservez le dernier jeu valide en affichant la date des données et l'état du rafraîchissement.
- **Distribution à grande échelle** : utilisez votre propre cache ou miroir pour servir vos utilisateurs.

L'exemple ci-dessous montre une lecture simple avec délai d'expiration ; une intégration continue doit y ajouter la mise en cache et le repli.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Interrogez d'abord le petit fichier d'état pour détecter les mises à jour ; vérifiez les détails de manière conditionnelle sans présumer qu'un identifiant d'instantané inchangé implique des octets identiques. Pour une cohérence stricte entre fichiers, épinglez le même SHA de commit Git complet et réconciliez les compteurs. Les miroirs pouvant avoir du retard, vérifiez la date des données lors d'un changement de source.

Ces pratiques limitent les requêtes redondantes et atténuent les pannes brèves, sans garantir une protection contre toutes les attaques. Les données du site Radar étant empaquetées à la compilation, une indisponibilité temporaire du JSON public n'affecte généralement pas la navigation sur le site déployé.

Consultez la [documentation complète de l'API](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) pour les champs, le cache, le repli et l'attribution.

## Contribuer et maintenir

- **Enregistrer un plugin** : ajoutez le topic `dsh-plugin` à votre dépôt public ou soumettez une PR au [registre communautaire](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md).
- **Corriger un verdict** : ouvrez une [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) avec l'URL du dépôt, la version du plugin, la version de DSH et les journaux reproductibles.
- **Maintenir le moteur** : consultez le [guide du moteur](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md).
- **Maintenir le catalogue ou le site** : lisez les [règles de catalogage](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), le [guide du site](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md) et le [runbook](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Communauté

[dshfind.com](https://dshfind.com) propose des ressources d'apprentissage DSH, une marketplace de plugins et des liens communautaires.

Les auteurs, mainteneurs et utilisateurs peuvent rejoindre le groupe WeChat « DSH-Plugins Community Group 3 » :

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="QR code WeChat DSH-Plugins Community Group 3, mis à jour le 2026-10-16, valable jusqu'au 2026-10-23"></a>

Mis à jour le **2026-10-16**. L'image indique une validité jusqu'au **2026-10-23** ; contactez l'administrateur du groupe si le code a expiré. Cliquez sur l'image pour l'agrandir.

## Licence et remerciements

Le code et les données sont sous [licence MIT](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). Lors de la citation des données, veuillez mentionner DSH Plugin Radar et l'identifiant d'instantané correspondant.

Il s'agit d'un projet communautaire sans affiliation officielle avec DeepSeek ; les relevés et sélections ne constituent pas un aval officiel. Merci aux auteurs de plugins, aux contributeurs et à la communauté DSH.

Un merci particulier aux participants de la bêta fermée de DSH pour leurs retours, tests de plugins et rapports de bogues.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="Photo de groupe des participants à la bêta fermée de DSH (liste partielle)">
</p>

*Photo de groupe des membres de la bêta fermée de DSH · Ne couvre qu'une partie des participants et ne constitue pas une liste complète des contributeurs.*

Pour ajouter une attribution publique ou corriger les remerciements, ouvrez une [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) ou une PR.
