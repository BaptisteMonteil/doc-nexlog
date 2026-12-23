---
titre: Améliorations
statut: en revue
maj: 2026-12-23
---

# Améliorations

Liste vivante des idées pour rendre Nexlog meilleur. **Ce sont des propositions** : rien n'entre dans le planning sans un vote de l'équipe.

**Voter :** chacun inscrit son initiale (B, T, A, E) devant **cinq idées au plus**. Une idée qui réunit trois initiales entre dans le Gantt, avec un responsable.

L'effort est une estimation à la louche : petit (moins de trois jours à une personne), moyen (une à deux semaines), gros (un mois à plusieurs).

## Avant le pitch du 7 janvier

Rien à coder : ces quatre actions transforment nos promesses en preuves.

| N° | Action | Ce que ça change | Effort | Votes |
|---|---|---|---|---|
| 1 | Faire passer le [test de lecture](../../outils/test-de-lecture/README.md) à 8 à 10 proches | Notre premier chiffre obtenu avec de vraies personnes | Petit, outil prêt | |
| 2 | Mener deux ou trois [entretiens](../01-besoin/entretiens/README.md) de prestataires | La preuve que le besoin existe | Petit, guide prêt | |
| 3 | Chronométrer une installation, à deux, par quelqu'un qui ne l'a jamais faite | Vérifie les « 30 minutes » du pitch | Petit | |
| 4 | Montrer la [maquette de la console](console-prestataire.md) | Répond à « et avec 40 clients ? » | Petit, maquette prête | |

## Avant le gel du 30 avril

| N° | Idée | Ce que ça change | Effort | Rendu | Votes |
|---|---|---|---|---|---|
| 5 | **[Console du prestataire](console-prestataire.md)**, première vraie version | Le client principal peut enfin suivre plusieurs entreprises | Gros | J8, J9 | |
| 6 | **Bouton « J'ai un doute »** : une page interne où un salarié signale un e-mail, un appel ou un clic suspect | Nexlog apprend ce qu'aucun journal ne voit : le faux e-mail est l'incident le plus souvent déclaré par les petites entreprises | Moyen | J8, J9 | |
| 7 | **Canal de secours** : SMS ou notification quand l'e-mail ne part pas | Une attaque peut couper la messagerie. Sans second canal, l'alerte rouge se perd | Moyen | J9 | |
| 8 | **Exercice d'alerte** : une fausse alerte rouge, annoncée comme telle, avec le temps de réaction | Le client voit qui répond et en combien de temps. Le rapport mensuel en garde la preuve | Petit | J7, J8 | |
| 9 | **Trois voyants d'hygiène** : dernière sauvegarde, mises à jour, antivirus | Prévenir avant l'attaque, pas seulement pendant | Moyen | J7, J9 | |
| 10 | **Assistant de signalement** : chronologie exportable et comptes à rebours (plainte 72 h, CNIL 72 h) | Fonction déjà prévue au [périmètre](../00-projet/perimetre.md), utile à l'assureur | Moyen | J7 | |
| 11 | **[Règles complémentaires](../../outils/regles-complementaires/README.md)** ajoutées au prototype | Six attaques de plus, déjà essayées | Petit, prêt | J4, J9 | |
| 12 | **Liste de programmes de l'agent allongée** (AnyDesk portable, rclone, ngrok) | Voit les outils lancés sans installation et l'envoi de fichiers vers l'extérieur | Petit | J9 | |
| 13 | **Versions signées** | L'installation vérifie aujourd'hui une empreinte publiée au même endroit que le programme : une signature séparée est plus sûre | Petit | J4, J6 | |
| 14 | **Banc de mesure** : Nexlog et Wazuh sur la même machine, avec un wattmètre | Donne un chiffre à « léger », et la partie RSE du rapport | Moyen | J7, J9 | |

## Pour marquer les esprits le jour J

| N° | Idée | Ce que ça change | Effort | Rendu | Votes |
|---|---|---|---|---|---|
| 15 | **Veilleuse Nox** : une petite lampe à l'accueil, verte, orange ou rouge | L'état de l'entreprise se voit sans ouvrir un écran. En démonstration, la lampe passe au rouge devant le jury | Petit, matériel peu coûteux | J8, J9 | |
| 16 | **Deux écrans face à face** : celui du gérant et celui du prestataire, pendant la même attaque | Montre l'escalade à deux niveaux sans l'expliquer | Petit | J8, J9 | |

## À raconter dans le rapport, sans les coder

| Idée | Pourquoi plus tard |
|---|---|
| **Connexions à Microsoft 365** | Notre plus grand angle mort : beaucoup de petites entreprises ont leurs e-mails et leurs fichiers dans le cloud, où nos agents ne vont pas. Demande un accès au compte de chaque client |
| **Box, pare-feu et NAS** | Un agent Linux peut déjà transmettre leurs journaux, mais aucune règle ne les lit |
| **Fichiers pièges** | Même idée que le compte piège, avec un faux document. Demande d'activer un audit Windows de plus |

## Ce qu'on déconseille

| Fausse bonne idée | Pourquoi |
|---|---|
| Une IA qui rédige ou discute | Contraire à la [décision du 9 décembre](../03-organisation/decisions.md#décisions-prises) et à notre meilleur argument : la même alerte donne toujours le même texte |
| Bloquer une machine automatiquement | Une erreur arrête l'activité d'un client. Aujourd'hui, un serveur Nexlog piraté ne peut rien commander aux machines : il faut garder cette qualité |
| Une application mobile | Les e-mails et leurs pages de réponse marchent déjà sur un téléphone |
| Tout héberger dans le cloud | On perd « vos données restent chez vous » |
| PostgreSQL dès maintenant | Aucun besoin, même pour la console : voir [le calcul](console-prestataire.md#pourquoi-ces-choix) |
| Ajouter des règles pour faire du nombre | Chaque règle est une occasion de fausse alerte. Une règle n'entre que si elle passe les 270 jours simulés sans question de plus |
