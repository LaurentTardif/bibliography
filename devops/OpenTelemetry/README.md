# OpenTelemetry

**OpenTelemetry (OTel)** est un framework d'observabilité *vendor-neutral* (projet CNCF) qui
normalise la façon de **générer, collecter et exporter** les données de télémétrie d'une
application — sans se lier à un outil de monitoring en particulier. Une seule instrumentation,
plusieurs backends possibles.

## Les trois signaux

| Signal | Ce qu'il répond | Exemple |
|--------|-----------------|---------|
| **Traces** | *Où* le temps est passé dans une requête distribuée | une requête HTTP traversant 4 services |
| **Metrics** | *Combien* / *à quelle fréquence*, agrégé dans le temps | nombre de requêtes/s, latence p95 |
| **Logs** | *Quoi* précisément à un instant t | message d'erreur applicatif |

Deux mécanismes transverses relient ces signaux : le **Context** (propagation de l'identifiant de
trace entre services) et le **Baggage** (paires clé/valeur métier attachées à la requête).

## Architecture

```mermaid
flowchart LR
    subgraph APP["Application"]
        CODE["Code métier"]
        SDK["SDK OTel + auto-instrumentation"]
        CODE --> SDK
    end

    SDK -- "OTLP (gRPC / HTTP)" --> COL

    subgraph COL["OpenTelemetry Collector"]
        direction LR
        R["Receivers"] --> P["Processors<br/>(batch, filtre, enrichissement)"] --> E["Exporters"]
    end

    E --> PROM["Prometheus / Grafana<br/>(metrics)"]
    E --> JAEGER["Jaeger / Tempo<br/>(traces)"]
    E --> LOKI["Loki / Elastic<br/>(logs)"]
```

Le **Collector** est optionnel mais recommandé : il découple l'application des backends (on change
de backend sans retoucher le code) et centralise le traitement (échantillonnage, filtrage,
enrichissement) avant export. Le protocole d'échange est **OTLP**.

## Types de métriques

| Type | Usage |
|------|-------|
| **Counter** | valeur qui ne fait qu'augmenter (nb de requêtes) |
| **Gauge** | valeur instantanée qui monte et descend (mémoire utilisée) |
| **Histogram** | distribution de valeurs par intervalles (latences) |
| **Summary** | quantiles calculés côté client |

## Conventions sémantiques

Pour que la télémétrie soit exploitable quel que soit l'outil, OTel définit des **noms d'attributs
normalisés** : `http.request.method`, `db.system`, `k8s.pod.name`, `cloud.region`… Ce vocabulaire
partagé est ce qui rend les dashboards et les corrélations réutilisables d'un projet à l'autre.

Référence officielle : <https://opentelemetry.io/docs/specs/semconv/attributes-registry/>

## Dans ce dossier

- [Conventions sémantiques — attributs par domaine](OpenTelemetry.md) — registre détaillé
  (`cloud.*`, `db.*`, `http.*`, `k8s.*`, `network.*`, `rpc.*`…).
- [Metrics & concepts](OpenTelemetryMetrics.md) — Baggage, Context, types de métriques,
  OpenMetrics et exemples d'exporters (Ceph, GitLab).
- [Conventions sémantiques — table unique](OpenTelemetryOneTable.md) — l'ensemble des attributs
  regroupés dans un seul tableau.
