---
titre: Architecture
statut: en revue
maj: 2026-12-23
---

# Architecture

Cette page décrit le prototype 0.2.0. Le détail est dans [ARCHITECTURE.md](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/ARCHITECTURE.md), à côté du code.

```mermaid
flowchart LR
  subgraph Machines["Ordinateurs surveillés"]
    W["Agent Windows"]
    L["Agent Linux"]
  end
  subgraph Serveur["Serveur Nexlog"]
    R["Réception"] --> M["Moteur de règles"]
    M --> B[("Base SQLite<br/>30 jours")]
    B --> A["Archives chaînées<br/>180 jours"]
    B --> I["Interface web"]
    M --> C["E-mails"]
  end
  W -->|"TLS 1.3, port 8443"| R
  L -->|"TLS 1.3, port 8443"| R
  C --> G["Gérant :<br/>une question simple"]
  C --> P["Prestataire :<br/>un dossier technique"]
  N["Navigateur"] -->|"HTTPS, port 443"| I
```

## Le trajet d'un événement

1. **Lecture.** L'agent lit les journaux de Windows ou de Linux, et surveille quelques fichiers sensibles.
2. **Tri.** Ce qui ne sert à aucune règle reste sur la machine.
3. **Envoi.** Les événements partent par petits lots compressés et chiffrés.
4. **Accusé de réception.** L'agent n'avance qu'une fois le lot écrit sur le disque du serveur. Après une coupure, il reprend au bon endroit.
5. **Analyse.** Le serveur traduit l'événement dans un format commun, puis applique les règles, le contexte et la corrélation.
6. **Conservation.** 30 jours en base, 180 jours en archives. Chaque archive contient l'empreinte de la précédente, donc une modification se voit.

## Choix techniques du prototype

| Sujet | Choix | Pourquoi | Validé en équipe ? |
|---|---|---|---|
| Langage | Rust | Très peu de mémoire, un seul programme à installer, moins de failles liées à la mémoire | Non |
| Base de données | SQLite | Rien à administrer, suffisant pour une entreprise par serveur | Non, le pitch annonce PostgreSQL |
| Règles | Format Sigma, moteur maison | Format ouvert et connu de la profession | Non |
| Transport | TLS 1.3, un certificat par machine | Un faux agent ou un faux serveur est refusé | Oui sur le principe |
| Interface | HTML, CSS et JavaScript sans bibliothèque | Légère, rien à mettre à jour | Non |
| Explications | Fiches rédigées, sans IA | Texte fiable et toujours identique | Oui, 9 décembre |

Les points « Non » sont repris dans les [décisions à prendre](../03-organisation/decisions.md#à-trancher-en-équipe).

## Deux agents existent

| | Agent Go 0.1 | Agent Rust 0.2 |
|---|---|---|
| Auteur | Tancrède | Baptiste |
| Linux | Essayé sur Debian 13 | Essayé sur Debian 12 et 13, Ubuntu 24.04 |
| Windows | Pas encore | Essayé sur Windows Server 2025 |
| Identification | Jeton et empreinte du serveur | Certificat propre à chaque machine |
| Fonctionne avec le serveur actuel | Non, protocole différent | Oui |

Source pour l'agent Go : [compte rendu de test du 15 décembre](https://github.com/Nexlog-ptut/Nexlog-docs/blob/main/Nexlog_CR_test_agent_Linux_v0.1.pdf).

## Limites connues

- Une seule entreprise par serveur. C'est [voulu](../03-organisation/decisions.md#décisions-prises) : les données d'un client restent chez lui.
- E-mails seulement, ni SMS ni appel. Un e-mail peut arriver trop tard, ou ne pas partir si l'attaque touche la messagerie.
- Aucun agent pour les pare-feu, les bornes Wi-Fi ou les NAS.
- Un pirate administrateur peut arrêter l'agent. Nexlog signale l'arrêt, mais ne voit plus la suite.
