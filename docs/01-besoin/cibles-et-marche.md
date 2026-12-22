---
titre: Cibles et marché
statut: en revue
maj: 2026-12-23
---

# Cibles et marché

> Tout ce qui suit reste une **hypothèse** tant que nous n'avons pas mené d'entretiens. Objectif avant le pitch du 7 janvier : 2 ou 3 prestataires locaux, 1 ou 2 PME.

## Pour qui

| Rôle | Qui | Ce qu'il fait avec Nexlog |
|---|---|---|
| **Client principal** | Prestataire informatique local, 5 à 30 salariés, des dizaines de clients TPE et PME | Installe, surveille, traite les alertes, refacture le service |
| **Client secondaire** | PME de 50 à 250 salariés avec un informaticien interne | L'informaticien joue le rôle du prestataire |
| **Bénéficiaire** | TPE ou PME sans service sécurité | Reçoit des messages simples, répond oui ou non, lit un rapport mensuel |
| **Plus tard** | Collectivités | Achat public, cycle long |

## Qui d'autre existe

État de nos recherches au 9 décembre 2026, à revérifier avant chaque rendu.

| Solution | Ce qu'elle apporte | Notre différence |
|---|---|---|
| **Wazuh** | Gratuit, open source, très complet | Pensé pour des analystes ; Nexlog parle au gérant et au prestataire |
| **Huntress Managed SIEM** | SIEM géré pour PME et prestataires, analystes 24 h/24 | Le prestataire local garde la main, les données restent chez le client, tout est en français |
| **Elastic Security, Splunk** | Puissants, pour grandes structures | Plus simple et plus léger |
| **Graylog, Security Onion, CrowdSec, Microsoft Defender for Business** | Couvrent une partie du besoin | À comparer plus finement |

Deux pièges devant un jury informé :

- **La conformité n'est pas notre différence.** Wazuh 5.0 annonce des règles déjà reliées à ISO 27001 et NIS2.
- **L'IA non plus.** Des intégrations existent déjà chez les concurrents. Nous l'avons écartée exprès.

**Phrase de positionnement :** « Nexlog, c'est un SIEM pensé pour que votre prestataire informatique local puisse vous surveiller, en français, avec des données qui restent chez vous. »

## Pistes de prix (à vérifier en entretien)

| Offre | Pour qui | Principe |
|---|---|---|
| Nexlog Essentiel | TPE, par son prestataire | Quelques euros par poste et par mois |
| Nexlog PME | PME avec informaticien | Abonnement mensuel et boîtier |
| Nexlog Partenaire | Prestataire | Licence au volume, tarif dégressif, console multi-clients |

## Ce qu'il faut demander en entretien

1. Comment surveillez-vous la sécurité de vos petits clients aujourd'hui ?
2. Combien de temps cela prend-il, et qui s'en occupe ?
3. Racontez le dernier incident : comment l'avez-vous appris ?
4. Quels outils avez-vous essayés, et pourquoi les avoir gardés ou arrêtés ?
5. *(montrer une alerte Nexlog)* Que feriez-vous en recevant ceci ?
6. Vos clients paieraient-ils ce service ? Combien, et sous quelle forme ?

Chaque entretien donne une page datée dans ce dossier, sans le nom de la personne si elle ne l'a pas accepté.
