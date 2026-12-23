<p align="center"><img src="assets/logo.svg" alt="Nexlog" width="280"></p>

<p align="center"><strong>Tous vos logs, une alerte claire.</strong></p>

Ce dépôt réunit tout ce que l'équipe doit savoir sur Nexlog : le projet, la technique, le planning et les décisions. Si une information d'ici contredit un vieux message ou un vieux document, c'est ce dépôt qui fait foi. S'il se trompe, on le corrige ici.

**Nexlog** est un mini-SIEM facile à installer. Il surveille les ordinateurs d'une petite entreprise. Quand quelque chose cloche, le gérant reçoit un message simple et son prestataire informatique un dossier prêt à traiter.

Projet tutoré de BUT3 Réseaux et Télécommunications, parcours Cybersécurité, groupe 2, session 2026-2027. Équipe : Baptiste, Tancrède, Aurélien, Eloi.

![Page d'accueil du prototype](assets/captures/accueil.png)

## Où en est-on ? (23 décembre 2026)

| Sujet | État |
|---|---|
| Fiche projet (J1) | Rendue, oral passé le 18 novembre |
| **Pitch public (J2)** | **Prochaine échéance : 7 janvier 2027, 13 h 30** |
| Serveur et interface web | Prototype en Rust qui fonctionne, version 0.2.0 |
| Agent | Deux versions incompatibles : Go (0.1) et Rust (0.2). [À trancher](docs/03-organisation/decisions.md#d1--quel-agent-garder-) |
| Affiche (J3), résumé technique (J4), évaluation (J5) | [Premières versions](docs/03-organisation/jalons.md#ce-qui-est-déjà-préparé) à relire |
| Entretiens avec des prestataires et des PME | Aucun compte rendu à ce jour. [Guide prêt](docs/01-besoin/entretiens/README.md) |
| Améliorations | [Seize idées à voter](docs/05-ameliorations/README.md), [cinq outils prêts](outils/README.md) |

**À faire en premier :** lire les [décisions à prendre](docs/03-organisation/decisions.md#à-trancher-en-équipe), dont trois changent le contenu du pitch. Puis faire passer le [test de lecture](outils/test-de-lecture/README.md) à deux ou trois proches chacun pendant les vacances.

## Trouver une information

| Je cherche… | C'est ici |
|---|---|
| Le projet en deux minutes | [Vision](docs/00-projet/vision.md) |
| Ce que Nexlog fait, ne fait pas, et ce qui est déjà codé | [Périmètre](docs/00-projet/perimetre.md) |
| Qui fait quoi | [Équipe et rôles](docs/00-projet/equipe-roles.md) |
| Le sens d'un mot technique | [Glossaire](docs/00-projet/glossaire.md) |
| À qui on vend, contre qui | [Cibles et marché](docs/01-besoin/cibles-et-marche.md) |
| RGPD, NIS2, ISO 27001 | [Réglementation](docs/01-besoin/reglementation.md) |
| Écouter de vrais clients | [Entretiens](docs/01-besoin/entretiens/README.md) |
| Comment ça marche | [Architecture](docs/02-technique/architecture.md) |
| Comment une alerte est décidée et rédigée | [Détection et alertes](docs/02-technique/detection-et-alertes.md) |
| L'essayer ou l'installer | [Prise en main](docs/02-technique/prise-en-main.md) |
| Les chiffres qu'on peut citer, et leurs limites | [Essais et mesures](docs/02-technique/essais-et-mesures.md) |
| Comprendre et défendre le code | [Visite du code](docs/02-technique/visite-du-code.md) |
| Les dates de rendu et les consignes | [Jalons](docs/03-organisation/jalons.md) |
| Les tâches et leurs responsables | [Planning](docs/03-organisation/planning.md) |
| Ce qui est décidé, ce qui ne l'est pas | [Décisions](docs/03-organisation/decisions.md) |
| Ce qui peut mal tourner, et la parade | [Risques](docs/03-organisation/risques.md) |
| Les réunions | [Comptes rendus](docs/03-organisation/reunions/README.md) |
| Logo, couleurs, polices | [Charte graphique](docs/04-communication/charte-graphique.md) |
| Quoi dire au jury, aux prestataires, aux PME | [Discours](docs/04-communication/discours.md) |
| Les idées pour aller plus loin, et y voter | [Améliorations](docs/05-ameliorations/README.md) |
| Test, diagnostic, fiche, maquette, règles | [Outils](outils/README.md) |

## Les autres dépôts

| Dépôt | Contenu |
|---|---|
| [BaptisteMonteil/test-serveur-nexlog](https://github.com/BaptisteMonteil/test-serveur-nexlog) | Le prototype : serveur, agent Rust, règles, interface, et sa documentation technique détaillée |
| [Nexlog-ptut/Nexlog-docs](https://github.com/Nexlog-ptut/Nexlog-docs) | Premiers documents du 15 décembre (repris ici) et compte rendu de test de l'agent Go |
| [Nexlog-ptut/Nexlog-server](https://github.com/Nexlog-ptut/Nexlog-server), [Nexlog-ptut/Nexlog-agent](https://github.com/Nexlog-ptut/Nexlog-agent) | Vides pour l'instant |

## Modifier ce dépôt

Le mode d'emploi, au clic ou en ligne de commande, est dans [CONTRIBUTING.md](CONTRIBUTING.md).

> **Ce dépôt est public.** Jamais de mot de passe, de clé, de certificat, de vrai journal, ni d'adresse ou de numéro personnel.
