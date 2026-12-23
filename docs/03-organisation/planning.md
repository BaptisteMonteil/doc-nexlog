---
titre: Planning
statut: en revue
maj: 2026-12-23
---

# Planning

Copie du Gantt partagé en ligne au 23 décembre 2026. **Il reste la référence** pour l'avancement ; le lien circule dans la discussion de l'équipe.

> **Il existe maintenant deux Gantts en ligne**, et ce qu'on change dans l'un n'apparaît pas dans l'autre. Lequel garder : [décision D8](decisions.md#d8--quel-gantt-fait-foi-).

> **Le Gantt est en retard sur la réalité.** Plusieurs tâches y sont à 0 % alors que le prototype les couvre déjà, au moins en partie : elles sont marquées 🔧. À mettre à jour en réunion, une fois les [décisions](decisions.md) prises.

## Phase 1 : lancement du projet

| Tâche | Responsables | Dates | Gantt |
|---|---|---|---|
| P1-01 Cadrage | Baptiste | 16/10 au 31/10 | 100 % |
| P1-02 Nom et logo | Baptiste, Eloi | 31/10 au 14/11 | 100 % |
| P1-03 Veille SIEM et marché | Baptiste, Tancrède, Aurélien | 31/10 au 14/11 | 100 % |
| P1-04 Veille normes | Baptiste | 09/11 au 28/11 | 100 % |
| P1-05 Veille technique | Baptiste, Tancrède, Eloi | 11/11 au 12/12 | **50 %, échéance passée** |
| Jalon 1 | Baptiste, Aurélien, Eloi | 02/11 au 19/11 | 100 % |

## Phase 2 : infrastructure et développement

| Tâche | Responsables | Dates | Gantt |
|---|---|---|---|
| P2-01 Cahier des charges | Tous | 17/11 au 06/12 | 100 % |
| P2-02 Architecture générale 🔧 | Baptiste, Tancrède | 30/11 au 11/12 | **0 %, échéance passée** |
| P2-03 Conception du moteur de règles 🔧 | Eloi | 07/12 au 18/12 | **0 %, échéance passée** |
| P2-04 Maquettes de l'interface 🔧 | Baptiste, Eloi | 07/12 au 18/12 | **0 %, échéance passée** |
| P2-05 Documentation d'architecture | Tancrède, Aurélien | 07/12 au 18/12 | **0 %, échéance passée** |
| P2-06 Serveur Debian, réseau, comptes | Baptiste, Tancrède | 14/12 au 18/12 | **0 %, échéance passée** |
| **Jalon 2, pitch** | Baptiste, Aurélien, Eloi | 26/11 au 06/01 | 50 % |
| P2-07 Base de données 🔧 | Tancrède, Eloi | 04/01 au 08/01 | 0 % |
| P2-08 Agents Windows et Linux 🔧 | Baptiste | 09/01 au 15/01 | 0 % |
| P2-09 Réception sécurisée 🔧 | Baptiste, Tancrède | 11/01 au 22/01 | 0 % |
| Jalon 3, affiche | Aurélien, Eloi | 09/01 au 28/01 | 0 % |
| P2-10 Normalisation 🔧 | Baptiste, Tancrède, Eloi | 18/01 au 29/01 | 0 % |
| P2-11 Grille de criticité IERA | Eloi | 29/01 au 08/02 | 0 % |
| P2-12 API, authentification, tableau de bord 🔧 | Baptiste, Tancrède | 01/02 au 22/02 | 0 % |
| P2-13 Moteur de règles 🔧 | Aurélien, Eloi | 08/02 au 22/02 | 0 % |
| P2-14 Génération des alertes 🔧 | Aurélien | 22/02 au 28/02 | 0 % |
| P2-15 Pages machines et alertes 🔧 | Baptiste, Eloi | 26/02 au 19/03 | 0 % |
| Jalon 4, résumé technique | Tancrède, Aurélien, Eloi | 01/03 au 19/03 | 0 % |
| P2-16 Ergonomie | Baptiste, Aurélien, Eloi | 15/03 au 26/03 | 0 % |
| P2-17 Explications en français 🔧 | Tancrède | 22/03 au 09/04 | 0 % |
| P2-18 Suivi des incidents, e-mails 🔧 | Aurélien, Eloi | 10/04 au 16/04 | 0 % |
| P2-19 Rapports et intégrité des archives 🔧 | Aurélien, Eloi | 12/04 au 19/04 | 0 % |
| P2-20 État des agents 🔧 | Baptiste | 19/04 au 30/04 | 0 % |

## Phase 3 : finalisation et livraison

| Tâche | Responsables | Dates |
|---|---|---|
| P3-01 Scénarios d'attaque contrôlés 🔧 | Tous | 06/03 au 19/03 |
| P3-02 Tests fonctionnels | Tous | 19/04 au 02/05 |
| P3-03 Démonstration complète | Tous | 26/04 au 30/04 |
| Jalon 5, démarche projet | Tous | 26/04 au 18/05 |
| Jalon 6, analyse de risques | Tous | 26/04 au 19/05 |
| P3-04 Tests de sécurité | Baptiste, Aurélien | 03/05 au 12/05 |
| P3-05 Tests de performance sur le matériel | Tancrède | 10/05 au 17/05 |

## Phase 4 : évaluation

| Tâche | Responsables | Dates |
|---|---|---|
| Jalon 7, rapport d'opportunité | Tous | 01/05 au 04/06 |
| Jalon 8, vidéo et diaporama | Tous | 17/05 au 11/06 |
| Jalon 9, scénario de démonstration | Tous | 24/05 au 11/06 |

## Corrections proposées

- **P2-17** mentionne encore une « option Ollama », alors que l'IA est abandonnée depuis le 9 décembre.
- **Tâches absentes du Gantt :** [entretiens](../01-besoin/entretiens/README.md) avec des prestataires, [test de lecture](../../outils/test-de-lecture/README.md), [console](../05-ameliorations/console-prestataire.md) multi-clients, essai sur Windows 10 et 11.
- **Marge :** ne plus ajouter de fonction après le 30 avril, et garder les deux dernières semaines pour les répétitions.
- **Temps gagné :** le prototype couvre des tâches prévues jusqu'en avril. Ce temps peut aller aux essais réels, aux entretiens et à la relecture du code par toute l'équipe. Chacun doit pouvoir l'expliquer au J9 : voir la [visite du code](../02-technique/visite-du-code.md).
