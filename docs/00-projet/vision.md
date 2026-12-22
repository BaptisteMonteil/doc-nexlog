---
titre: Vision
statut: en revue
maj: 2026-12-23
---

# Vision

## En une phrase

**Nexlog est un mini-SIEM facile à installer qui permet aux prestataires informatiques de surveiller la sécurité de leurs clients TPE et PME : le gérant reçoit une alerte simple, le prestataire un dossier prêt à traiter.**

## Le problème

Dans une petite entreprise, personne ne surveille la sécurité informatique. Le gérant n'a ni le temps ni les connaissances, et il voit la cybersécurité comme un coût sans bénéfice visible. Son prestataire voudrait bien s'en charger, mais les outils existants sont lourds, souvent en anglais et pensés pour des analystes à plein temps. Ils produisent aussi trop de fausses alertes.

## Notre réponse

Nexlog lit les journaux des ordinateurs, relie les faits entre eux, écarte ce qui est normal et prévient la bonne personne avec le bon niveau de détail.

| Niveau | Ce qui se passe |
|---|---|
| 🟢 Vert | Personne n'est dérangé. L'information reste consultable. |
| 🟠 Orange | Le gérant reçoit **une** question : « Est-ce vous qui vous êtes connecté à PC-COMPTA à 3 h ? » Il répond « Oui, c'est nous » ou « Non, je ne sais pas ». |
| 🔴 Rouge | Le gérant et le prestataire sont prévenus tout de suite. |

C'est Nexlog qui décide de la gravité, pas le gérant. Si le gérant répond « Non », ou ne répond pas dans les 4 heures, le prestataire prend le relais.

## Nos trois promesses

| Promesse | Ce qu'elle veut dire | Preuve disponible | Preuve qui manque |
|---|---|---|---|
| **Léger** | Tourne sur un petit serveur ou un mini-PC | 10 Mo de mémoire au démarrage du serveur | Mesure sur un vrai mini-PC, comparaison avec Wazuh |
| **Peu de fausses alertes** | Une alerte mérite d'être lue | 9 questions en 270 jours simulés pour 7 machines | Plusieurs semaines sur de vraies machines |
| **Compréhensible** | Un non-spécialiste comprend et sait quoi faire | Une fiche en français par règle | Test de lecture par des non-techniciens |

Tant que la dernière colonne n'est pas remplie, on parle d'objectifs, pas de résultats acquis. Détail : [Essais et mesures](../02-technique/essais-et-mesures.md).

## Ce que chacun y gagne

- **L'entreprise** est protégée sans y passer de temps, et garde des preuves à montrer à ses clients et à son assureur.
- **Le prestataire** ajoute un service mensuel à ses contrats, et intervient plus vite car le diagnostic est déjà fait.

## Ce que Nexlog n'est pas

Nexlog observe et prévient. Il ne bloque rien, ne remplace pas un antivirus et ne rend pas une entreprise « conforme ». Le détail est dans le [périmètre](perimetre.md).
