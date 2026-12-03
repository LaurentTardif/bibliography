# Sécurité Docker

Un conteneur est **isolé mais partage le noyau** de l'hôte : l'isolation est partielle, et la
surface d'attaque se situe surtout au niveau du noyau. Sécuriser Docker, c'est agir à chaque
maillon — de l'**image** jusqu'à l'**hôte** — et non sur un seul point.

## La chaîne à protéger

```mermaid
flowchart LR
    DF["Dockerfile<br/>pas de secrets, non-root"] --> IMG["Image<br/>versions pinnées, scannée"]
    IMG --> REG["Registry<br/>Content Trust (signature)"]
    REG --> ENG["Docker Engine / daemon<br/>namespaces, cgroups, capabilities"]
    ENG --> HOST["Hôte / noyau<br/>AppArmor, SELinux"]
    ENG --> DATA["Données<br/>volumes, FS read-only"]
```

## Mécanismes natifs du noyau

Docker s'appuie par défaut sur : **namespaces** (isolation), **cgroups** (limites de ressources),
**capabilities** Linux (`libcap`, privilèges réduits) et les modules de sécurité **AppArmor** /
**SELinux**.

## Bonnes pratiques clés

| Niveau | À faire |
|--------|---------|
| **Dockerfile** | pas de secrets en clair, `COPY` plutôt que `ADD`, retirer les `setuid`/`setgid` inutiles, `HEALTHCHECK`, `gosu` plutôt que `sudo` |
| **Image** | épingler les versions des images de base et des paquets, télécharger via GPG/certificats, scanner les vulnérabilités connues |
| **Exécution** | ne pas tourner en `root`, créer un utilisateur dédié, système de fichiers en **lecture seule** |
| **Confiance** | activer **Docker Content Trust** pour garantir l'intégrité des images du publieur au consommateur |
| **Outillage** | **Clair** pour scanner les images à la recherche de CVE connues |

## Dans ce dossier

- [docker_security.md](docker_security.md) — le détail : mécanismes d'isolation, politique de
  sécurité, sécurité des images (y compris Docker Hub), du socle Engine, du partage de données et
  de l'écosystème, checklist complète et scanner **Clair**.
