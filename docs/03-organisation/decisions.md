---
titre: Décisions
statut: en revue
maj: 2026-12-23
---

# Décisions

Une décision prise en équipe s'écrit ici, le jour même. Cette page servira directement au jalon 5.

## À trancher en équipe

D1, D2 et D4 sont à régler **avant le pitch du 7 janvier**.

### D1 : quel agent garder ?

L'agent Go de Tancrède et l'agent Rust de Baptiste ne parlent pas le même protocole.

| Option | Pour | Contre |
|---|---|---|
| Agent Rust | Marche déjà avec le serveur, sous Linux et Windows | Le travail en Go est mis de côté ; il faut que Tancrède puisse reprendre ce code |
| Agent Go, adapté au protocole du serveur | Garde le travail de Tancrède | Protocole à réécrire, partie Windows à faire |

**Proposition :** garder l'agent Rust, et y reprendre ce que l'agent Go fait mieux. À décider avec Tancrède, qui porte la collecte.

### D2 : quelle base de données annoncer ?

La diapositive 9 du pitch annonce PostgreSQL. Le prototype utilise SQLite.

**Proposition :** SQLite, et corriger la diapositive : « base intégrée (SQLite) » et « règles au format Sigma ». PostgreSQL n'apporterait rien ici : un seul programme écrit, sur une seule machine.

### D3 : que veut dire IERA ?

Nos documents citent une grille « IERA » sans jamais l'expliquer. Le jury posera la question.

**Proposition :** écrire sa définition ici, ou abandonner le sigle et parler du score de 0 à 100 du prototype.

### D4 : qui fait quoi, vraiment ?

Les [rôles](../00-projet/equipe-roles.md) et le [Gantt](planning.md) ne concordent pas. La diapositive « Notre équipe » attend encore les intitulés.

### D5 : où vit la documentation ?

Il existe deux dépôts : celui-ci, sur un compte personnel, et `Nexlog-ptut/Nexlog-docs`, dans l'organisation de l'équipe.

**Proposition :** n'en garder qu'un, dans l'organisation, pour qu'il appartienne aux quatre. En attendant, on n'écrit que dans celui-ci.

### D6 : adopter le prototype comme base officielle ?

Le code est dans le dépôt d'essai de Baptiste. Les dépôts `Nexlog-server` et `Nexlog-agent` de l'équipe sont vides.

**Proposition :** après relecture par les quatre, le déplacer dans l'organisation.

### D7 : logo définitif et nom de la mascotte

Le logo et le hibou du prototype ont été redessinés d'après nos images. Il faut choisir la version officielle, et valider ou non le nom « Nox ».

### D8 : quel Gantt fait foi ?

Deux Gantts existent en ligne. Le premier est celui de l'équipe. Le second reprend ses 39 tâches et en propose 23 de plus, dont les entretiens et les essais, avec un compte rendu de réunion guidé.

**Proposition :** choisir à la réunion de rentrée, reporter l'avancement dans celui qu'on garde, et ne plus toucher à l'autre.

### D9 : quelles améliorations retient-on ?

Quatorze idées sont [classées et prêtes à être votées](../05-ameliorations/README.md).

**Proposition :** cinq votes par personne avant le pitch. Trois votes sur une idée la font entrer dans le Gantt.

## Décisions prises

| Date | Décision | Raison |
|---|---|---|
| Novembre 2026 | Le projet s'appelle **Nexlog** (ancien nom : HandySOC) | Nom court, lié aux journaux |
| 09/12/2026 | **Pas d'IA** pour rédiger les alertes | Fiabilité, légèreté, textes vérifiés par l'équipe |
| 09/12/2026 | Le client principal est le **prestataire informatique local** | Il a les clients, les compétences et un intérêt à vendre le service |
| 09/12/2026 | **Escalade à deux niveaux**, décidée par Nexlog | Le gérant ne peut pas juger la gravité |
| 09/12/2026 | NIS2 et ISO 27001 sont des **arguments d'appui** | Nexlog ne rend pas conforme |
| 16/12/2026 | Identité visuelle autour d'un **hibou** (charte v2.0) | Il veille la nuit et voit dans le noir |
| 23/12/2026 | **Pas de console du prestataire** réunissant plusieurs clients | Elle ferait sortir des données de l'entreprise |

Ces lignes ont été reconstituées à partir de nos échanges et du document de cadrage. Si l'une d'elles n'a jamais été validée par les quatre, la remonter dans « À trancher ».

Pour une décision qui demande plus d'une ligne : [modèle](../../modeles/decision.md).
