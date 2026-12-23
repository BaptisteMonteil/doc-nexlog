---
titre: Essais et mesures
statut: en revue
maj: 2026-12-23
---

# Essais et mesures

## Les chiffres qu'on peut citer

| Mesure | Résultat | À préciser quand on le cite |
|---|---|---|
| Fausses alertes | 9 questions en 270 jours, aucune fausse alerte urgente | Simulation, 7 machines, 65 982 événements |
| Attaques reconnues | 39 sur 39 | Simulation, 13 attaques en 3 variantes |
| Mémoire du serveur | 10 Mo au démarrage, 27 Mo avec 2 millions d'événements | Machine virtuelle à 2 processeurs |
| Processeur du serveur | Moins de 0,1 % | 50 machines actives |
| Débit maximal | 63 000 événements par seconde | Machine virtuelle à 2 processeurs |
| Mémoire propre de l'agent | 0,9 Mo sous Linux, 2,3 Mo sous Windows | 9 à 13 Mo au total sous Linux, 9 Mo sous Windows |
| Du fait à l'enregistrement | 1,9 seconde en médiane | 12 mesures |

> **La limite à dire honnêtement :** les règles, l'activité simulée et les attaques simulées ont le même auteur. Ces chiffres prouvent que rien n'est cassé. Ils ne donnent pas le taux de fausses alertes chez un vrai client.

Source et méthode : [TESTS.md](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/TESTS.md).

## Ce qui a été essayé pour de vrai

- **Prototype Rust :** Debian 12, Debian 13, Ubuntu 24.04 et Windows Server 2025. GitHub rejoue ces essais à chaque modification.
- **Agent Go 0.1 (15 décembre) :** démarrage, lecture de journald et connexion chiffrée validés sur Debian 13. Il reste à confirmer sur la VM la reprise après coupure et la réception côté serveur.

- **Compte piège (23 décembre) :** sur Ubuntu 24.04, avec le vrai serveur, le vrai agent et un vrai service SSH. Une seule tentative de connexion, et les deux e-mails partent environ deux secondes plus tard. Détails et essais des [règles complémentaires](../../outils/regles-complementaires/README.md#ce-que-donnent-les-essais).

## Ce qui reste à prouver

| Preuve | Pour quel rendu | Responsable |
|---|---|---|
| Temps d'installation chronométré (objectif : moins de 30 minutes) | J2, J8 | À attribuer |
| Test de lecture : 5 alertes lues par des non-techniciens. [Outil prêt](../../outils/test-de-lecture/README.md) | J2, J7 | À attribuer |
| Agent sur Windows 10 et 11 | J4, J9 | À attribuer |
| E-mails avec une vraie messagerie | J9 | À attribuer |
| Contrôleur de domaine Windows | J9 | À attribuer |
| Mesures sur un vrai mini-PC | J4, J9 | À attribuer |
| Comparaison avec Wazuh sur le même matériel | J7, J9 | À attribuer |
| Quelques semaines d'activité réelle | J7 | À attribuer |
| Temps de traitement d'un incident, avec et sans Nexlog | J7 | À attribuer |
