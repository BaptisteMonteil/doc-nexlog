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

## Les chiffres du besoin

| Chiffre | Source | À préciser quand on le cite |
|---|---|---|
| **39 %** des TPE et PME ont connu un incident cyber en un an | [Baromètre France Num 2026](https://www.entreprises.gouv.fr/espace-presse/barometre-france-num-2026-quatre-tpe-pme-sur-dix-utilisent-desormais-lintelligence), 9 655 entreprises | Réponses déclaratives, tous types d'incidents |
| **16 %** seulement ont une solution de détection d'attaque | [Sondage OpinionWay pour Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/medias/2025/10/CP-TPE-PME-07102025-3.pdf), 588 entreprises, été 2025 | Enquête ouverte à tous, échantillon non représentatif |
| **80 %** ne sont pas prêtes à une attaque, ou ne le savent pas | Même sondage | 49 % répondent non, 31 % ne savent pas |
| **24 %** ont une procédure écrite en cas d'attaque | Même sondage | |

**Le piège :** le second sondage compte 16 % de victimes, pas 39 %. Les questions et les échantillons sont différents. Ne citer qu'un des deux, avec sa source.

## Qui d'autre existe

État de nos recherches au 9 décembre 2026, à revérifier avant chaque rendu.

| Solution | Ce qu'elle apporte | Notre différence |
|---|---|---|
| **Wazuh** | Gratuit, open source, très complet | Pensé pour des analystes ; Nexlog parle au gérant et au prestataire. Il demande aussi une machine plus puissante, voir ci-dessous |
| **Huntress Managed SIEM** | SIEM géré pour PME et prestataires, analystes 24 h/24 | Le prestataire local garde la main, les données restent chez le client, tout est en français |
| **Elastic Security, Splunk** | Puissants, pour grandes structures | Plus simple et plus léger |
| **Graylog, Security Onion, CrowdSec, Microsoft Defender for Business** | Couvrent une partie du besoin | À comparer plus finement |

**Le poids.** Pour 1 à 25 machines, la [documentation de Wazuh 5.0](https://documentation.wazuh.com/current/quickstart.html) recommande 4 processeurs, 8 Go de mémoire et 120 Go de disque. [Celle de notre prototype](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/INSTALLATION.md#1-ce-quil-faut) demande 1 processeur, 512 Mo et 10 Go. Ce sont deux recommandations écrites, pas une mesure : la comparaison sur la même machine [reste à faire](../05-ameliorations/README.md).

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

Message pour obtenir le rendez-vous, déroulé des vingt minutes et modèle de compte rendu : [Entretiens](entretiens/README.md).
