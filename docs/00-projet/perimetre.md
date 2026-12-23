---
titre: Périmètre
statut: en revue
maj: 2026-12-23
---

# Périmètre

Les priorités viennent du document d'équipe du 15 décembre. La dernière colonne dit ce que contient le prototype [test-serveur-nexlog](https://github.com/BaptisteMonteil/test-serveur-nexlog) en version 0.2.0.

- **POC** : indispensable, à montrer au jury en juin.
- **Souhaitable** : après le POC, si le temps le permet.
- **Évolution** : pour un futur produit.

## Ce que Nexlog fait

| Domaine | Fonction | Priorité | Prototype |
|---|---|---|---|
| Collecte | Agent Windows | POC | ✅ Essayé sur Windows Server 2025 seulement |
| Collecte | Agent Linux | POC | ✅ Debian 12 et 13, Ubuntu 24.04 |
| Collecte | Envoi chiffré et authentifié | POC | ✅ TLS 1.3, un certificat par machine |
| Collecte | Alerte si un agent se tait | POC | ✅ |
| Collecte | Reprise sans perte après une coupure | Souhaitable | ✅ |
| Collecte | Réglage de l'audit Windows fourni | Souhaitable | ✅ |
| Analyse | Format commun des événements | POC | ✅ |
| Analyse | Moteur de règles, livrées et personnalisées | POC | ✅ 49 règles au format Sigma |
| Analyse | Une page par règle essentielle | POC | 🟡 Une fiche par règle, un tableau commun |
| Fausses alertes | Seuils et regroupement des doublons | POC | ✅ |
| Fausses alertes | Exceptions (liste blanche) | Souhaitable | ✅ |
| Fausses alertes | Corrélations | Souhaitable | ✅ Attaque en plusieurs étapes, propagation |
| Fausses alertes | Apprentissage des habitudes | Évolution | ✅ |
| Alertes | Niveaux de criticité écrits | POC | 🟡 Score de 0 à 100 ; la grille IERA reste [à définir](../03-organisation/decisions.md#d3--que-veut-dire-iera-) |
| Alertes | Explication en français en 4 blocs | POC | ✅ |
| Alertes | Deux niveaux de lecture | Souhaitable | ✅ Message simple au gérant, dossier au prestataire |
| Alertes | E-mails | POC | 🟡 Vérifiés avec un serveur local, pas avec Gmail, OVH ou Microsoft 365 |
| Alertes | SMS ou messagerie d'équipe | Évolution | ❌ |
| Interface | Liste, détail et suivi des alertes | POC | ✅ |
| Interface | Tableau de bord | Souhaitable | ✅ |
| Interface | Rapport mensuel d'une page | Évolution | ✅ |
| Interface | Console du prestataire, plusieurs clients | Souhaitable | 🟡 [Maquette et découpage](../05-ameliorations/console-prestataire.md) prêts, rien de codé |
| Sécurité | Connexion et rôles | POC | ✅ Administrateur, prestataire, lecteur |
| Sécurité | Double authentification | Souhaitable | ✅ |
| Sécurité | Durée de conservation réglable, purge | Souhaitable | ✅ 30 jours en base, 180 jours en archives |
| Conformité | Correspondance entre règles et ISO 27001 | Souhaitable | ✅ |
| Conformité | Diagnostic en 10 questions | Souhaitable | 🟡 [Page séparée](../../outils/diagnostic/index.html), hors du prototype |
| Conformité | Assistant de signalement, dossier de preuves | Souhaitable | ❌ |
| Démo | Attaques rejouables | POC | ✅ 13 attaques |
| Démo | Mesures sur le matériel cible | POC | ❌ Faites sur machine virtuelle, pas sur mini-PC |

La console du prestataire et le domaine « Conformité » ne figurent pas dans le document du 15 décembre. Ils viennent du cadrage du 9 décembre.

## Ce que Nexlog ne fait pas

| Hors périmètre | Pourquoi |
|---|---|
| Bloquer une attaque | C'est le rôle d'un EDR. Une action automatique peut casser une machine saine. |
| Remplacer un antivirus | Nexlog lit les journaux, pas les fichiers ni la mémoire. |
| Fournir des analystes 24 h/24 | C'est le prestataire local qui traite les alertes. |
| Rendre conforme au RGPD, à NIS2 ou à ISO 27001 | Nexlog aide à détecter, dater et documenter. Le reste dépend de l'entreprise. |
| Rédiger les alertes avec une IA | Les textes sont écrits d'avance et relus. La même alerte donne toujours le même texte. |
| Lire les journaux du cloud ou des équipements réseau | À étudier après le POC. |

## Changer le périmètre

Les idées nouvelles se classent et se votent dans [Améliorations](../05-ameliorations/README.md). Ajouter ou retirer une fonction POC demande une ligne dans les [décisions](../03-organisation/decisions.md) : ce qu'on gagne, ce qu'on abandonne, l'effet sur le planning.
