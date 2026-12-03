# Configuration dynamique : etcd + confd

Externaliser la configuration d'une application dans un **magasin clé/valeur** (etcd) et
**régénérer automatiquement** les fichiers de configuration quand une valeur change, via **confd**.
L'application n'embarque plus ses valeurs : elle lit un fichier de conf que confd maintient à jour.

## Principe

- **etcd** — base clé/valeur distribuée : la source de vérité de la configuration
  (ex. `/myapp/database/url = postgres://…`).
- **confd** — binaire qui *surveille* des clés, rend un **template** avec leurs valeurs, écrit le
  fichier de configuration final puis lance une **commande de rechargement** du service.

## Flux

```mermaid
flowchart LR
    ETCD["etcd<br/>(clé/valeur)"] -- "watch / lookup" --> CONFD

    subgraph CONFD["confd"]
        direction TB
        RES["Resource (.toml)<br/>clés surveillées + commandes"]
        TMPL["Template (.tmpl)<br/>forme du fichier cible"]
    end

    CONFD -- "rend le template" --> CONF["Fichier de config généré<br/>(ex. app.conf, nginx.conf)"]
    CONF --> RELOAD["check_cmd + reload_cmd"]
    RELOAD --> SVC["Service applicatif"]
```

À chaque changement de valeur dans etcd, confd régénère le fichier, valide (`check_cmd`) puis
recharge le service (`reload_cmd`) — sans intervention manuelle.

## Concepts clés

| Élément | Rôle |
|---------|------|
| **Resource (TOML)** | déclare les clés à surveiller, le template à utiliser, le chemin de sortie et les commandes `check`/`reload` |
| **Template (Go `text/template`)** | gabarit du fichier final ; `{{getv "/myapp/url"}}` injecte une valeur |
| **Backend** | source des valeurs : etcd (par défaut ici), mais aussi Consul, env, Redis… |
| **check_cmd / reload_cmd** | valider la conf générée, puis recharger le service |

## Dans ce dossier

- [SampleConfiguration.md](SampleConfiguration.md) — **tutoriel pas à pas** : partir d'une appli
  qui a sa conf en dur, l'externaliser en template, la nourrir avec confd puis etcd, et finir avec
  Docker. **Commencer ici.**
- [confd.md](confd.md) — référence confd : installation, architecture, fichier resource TOML,
  fonctions de template, traversées de map avancées, exemples.
- [etcd.md](etcd.md) — référence etcd : installation, `get`/`set`/`delete`, API v2 vs v3,
  cluster local, liaison avec confd.
