# Gestion des dépendances

Un projet tire de nombreuses dépendances pour compiler et tourner. Chacune peut porter des **bugs**
ou des **failles**, et évolue au fil des versions. Maintenir une application dans le temps, c'est
donc **maîtriser les versions** de ses dépendances plutôt que laisser l'outil de build décider.

## Les quatre règles

| Règle | Pourquoi |
|-------|----------|
| **Nécessaires et suffisantes** | ne pas déclarer de dépendances transitives non utilisées directement |
| **Versionnées** | ne pas laisser le système choisir la version à votre place |
| **Scope défini** (`test` / `provided` / `runtime`…) | ne pas emporter en production des dépendances de test |
| **Mises à jour régulièrement** | ne pas conserver bugs et failles connus |

## Résolution Maven : « closest definition »

Quand une même dépendance apparaît à plusieurs endroits de l'arbre, Maven retient la version **la
plus proche** du projet. À profondeur égale, c'est la **première déclarée** qui gagne.

```mermaid
flowchart TD
    A["A (projet)"] --> B["B"]
    A --> E["E"]
    B --> C["C"]
    C --> D2["D 2.0"]
    E --> D1["D 1.0 ✓ retenue"]

    style D1 fill:#d7f0d7,stroke:#4a4
    style D2 fill:#f0d7d7,stroke:#a44
```

Ici `A → E → D 1.0` (profondeur 2) l'emporte sur `A → B → C → D 2.0` (profondeur 3). Cette
mécanique est **fragile** : elle dépend de la profondeur et de l'ordre de déclaration. Pour forcer
une version, on la **déclare explicitement** dans le POM du projet (elle devient alors la plus
proche).

## Verrouiller plutôt que subir

| Outil / notion | Rôle |
|----------------|------|
| **`<dependencyManagement>`** | imposer une version à toute la transitivité, sans ajouter la dépendance |
| **BOM** (`type=pom`, `scope=import`) | aligner d'un coup un ensemble cohérent de versions (Spring, Jackson…) |
| **Dependency convergence** (enforcer) | faire échouer le build en cas de versions divergentes |
| **`dependency:analyze`** | repérer les dépendances déclarées non utilisées et les « phantom » utilisées mais non déclarées |
| **`versions:display-dependency-updates`** | lister les mises à jour disponibles |

## Dans ce dossier

- [DependenciesManagement.md](DependenciesManagement.md) — le détail : mécanisme de médiation et sa
  fragilité, versionnage strict, BOM, scopes, mise à jour, et les commandes d'analyse
  (convergence, `analyze`, `display-dependency-updates`).
