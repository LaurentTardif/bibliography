# DevOps

[← Bibliography](../README.md)

Automatisation, configuration, monitoring, observabilité et outillage.

## Configuration & provisioning

- [Ansible](ansible/README.md) — automatisation sans agent.
- [Chocolatey](chocolatey/README.md) — gestionnaire de paquets Windows.
  - [PuppetChocolatey](chocolatey/PuppetChocolatey.md)
  - [Questions and best practices](chocolatey/Questions.md)
  - [Automation of internalisation](chocolatey/automated.md)
  - [PRO version](chocolatey/pro.md)
  - [Runtime](chocolatey/runtime.md)
- [Puppet](puppet/README.md) — gestion de configuration.
  - [Best practices and common traps](puppet/BestPractices_CommonTraps.md)
  - [Questions](puppet/questions.md)
- [Configuration dynamique : etcd + confd](condf_etcd/README.md) — config externalisée dans un store clé/valeur.
  - [Tutoriel : externaliser sa configuration](condf_etcd/SampleConfiguration.md)
  - [Confd](condf_etcd/confd.md)
  - [ETCD](condf_etcd/etcd.md)
- [Configuration centralisée (Spring Cloud Config)](services/configuration/README.md)
  - [Détail : Config Server pas à pas](services/configuration/SpringBootConfig.md)

## Monitoring & observabilité

- [OpenTelemetry](OpenTelemetry/README.md) — traces, métriques, logs vendor-neutral.
  - [Conventions sémantiques — attributs](OpenTelemetry/OpenTelemetry.md)
  - [Metrics & concepts](OpenTelemetry/OpenTelemetryMetrics.md)
  - [Conventions sémantiques — table unique](OpenTelemetry/OpenTelemetryOneTable.md)
- [Prometheus](monitoring/prometheus/README.md) — métriques et alerting.
  - [Prometheus, Alertmanager, Grafana and cachet](monitoring/prometheus/MonitoringChain.md)
  - [Prometheus, Grafana & Grok exporter](monitoring/prometheus/MonitoringGrok.md)
- [NAGIOS](monitoring/nagios/README.md) — supervision classique.
- [elk](monitoring/elk/README.md) — Elasticsearch, Logstash, Kibana.
- [monitoring](monitoring/monitoring/README.md) — notes générales.

## Outillage & plateforme

- [Git](git/README.md) — contrôle de version.
- [Maven](maven/README.md) — build et dépendances Java.
- [NGINX](nginx/README.md) — reverse proxy, configuration.
- [Registry](registry/README.md) — registres d'artefacts.
  - [Nexus](registry/nexus.md)
  - [Questions](registry/questions.md)
- [Sécurité Docker](security/README.md) — durcir images et Engine.
  - [Détail : images, Engine, Clair](security/docker_security.md)
- [Summary devops tools](summary/README.md) — récapitulatif des outils.
