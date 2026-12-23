---
titre: Test de lecture
statut: en revue
maj: 2026-12-23
---

# Test de lecture

Nous promettons des alertes « compréhensibles ». Personne ne l'a encore mesuré. Ce test donne un premier chiffre en quatre minutes par personne.

![Le même événement, deux versions](../../assets/captures/deux-versions.png)

Chaque participant lit cinq messages. Certains sont des alertes techniques, les autres des messages de Nexlog. Pour chacun, il dit si c'est urgent, ce qu'il ferait en premier et s'il a compris.

## Le faire passer

1. Envoyer [la page](index.html) (voir [comment l'ouvrir](../README.md#ouvrir-un-outil)) à 8 à 10 personnes **qui ne travaillent pas dans l'informatique** : parents, amis, commerçants.
2. Ne rien expliquer et ne pas aider. « Je ne comprends pas » est une réponse utile.
3. Chacun renvoie un code qui commence par `NEX1`. Il ne contient que les réponses et le temps.
4. Ouvrir la même page, cliquer sur **dépouiller les codes reçus**, coller tous les codes.

Pour équilibrer les deux séries, terminer le lien par `?serie=A` pour une personne sur deux et par `?serie=B` pour l'autre. Sans rien préciser, la série est tirée au sort.

## Ce qu'on mesure

| Mesure | Comment |
|---|---|
| Bon premier geste | La réponse est celle que conseille la fiche |
| Bonne gravité | La réponse correspond au niveau de Nexlog. Pour le nouvel administrateur, « à vérifier » et « urgent » comptent tous les deux |
| Compréhension ressentie | Note de 1 à 5 |
| Temps | Du début de la lecture à la validation |

Chaque situation est lue dans une version par la moitié des participants, et dans l'autre version par l'autre moitié. Personne ne voit deux fois la même.

## Comment le dire au jury

La page de dépouillement écrit la phrase à citer. À dire en même temps :

- c'est un petit échantillon, recruté par nous : donner des nombres (« 17 fois sur 20 »), pas des pourcentages ;
- nous avons écrit les alertes techniques. Une fois Wazuh installé pour la comparaison, les remplacer par ses vraies alertes ;
- la version Nexlog contient les gestes à faire. C'est justement ce que nous apportons, mais cela l'avantage sur la question du premier geste.

Si Nexlog fait moins bien quelque part, **le garder dans les résultats** : c'est la fiche à réécrire, et un bon exemple pour le jalon 5.

## Changer une situation

Les textes sont en haut du script de `index.html`, dans `SITUATIONS`. Ceux de Nexlog doivent rester identiques aux règles du prototype.
