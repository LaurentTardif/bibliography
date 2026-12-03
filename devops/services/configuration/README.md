# Configuration centralisée (Spring Cloud Config)

Plutôt que de dupliquer la configuration dans chaque application, on l'**externalise** dans un dépôt
versionné et on intercale un **Config Server** entre les applications et ce dépôt. Les clients
récupèrent leur configuration **au démarrage** et peuvent la **rafraîchir sans redémarrer**.

## Principe

```mermaid
flowchart LR
    GIT["Dépôt Git<br/>(fichiers de conf versionnés)"] --> CS

    subgraph CS["Config Server (@EnableConfigServer)"]
        direction TB
        SRV["Spring Boot + spring-cloud-config-server"]
    end

    CS -- "au démarrage" --> C1["Client A<br/>spring-cloud-config-client"]
    CS -- "au démarrage" --> C2["Client B"]
    C1 -. "/actuator/refresh" .-> CS
```

Le **Config Server** est une application Spring Boot ordinaire à laquelle on ajoute l'annotation
`@EnableConfigServer`. Il sert de passerelle vers un dépôt (typiquement Git) qui fait foi.

## Concepts clés

| Élément | Rôle |
|---------|------|
| **Config Server** | expose la configuration ; activé par `@EnableConfigServer` |
| **Backend Git** | stocke les fichiers de conf (`application.yml`, `app-{profil}.yml`) versionnés |
| **Client** | application qui lit sa conf depuis le serveur au démarrage |
| **Refresh** | recharger la conf à chaud (`/actuator/refresh`) sans redémarrer le client |

## Dans ce dossier

- [SpringBootConfig.md](SpringBootConfig.md) — le pas à pas : dépendances Maven, mise en place du
  Config Server, application cliente et test de bout en bout.
