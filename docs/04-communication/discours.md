---
titre: Discours
statut: en revue
maj: 2026-12-23
---

# Discours

- **Slogan :** « Tous vos logs, une alerte claire. »
- **Signature :** « La sécurité lisible, même sans expert. »

## Pitch de 30 secondes

> Dans une PME de 20 personnes, personne ne surveille la sécurité informatique. Son prestataire voudrait bien le faire, mais les outils sont trop lourds, trop chers et en anglais. Nexlog s'installe en 30 minutes sur un simple mini-PC. Il surveille tous les ordinateurs, et quand quelque chose cloche, il envoie au gérant un message clair (« Est-ce vous qui vous êtes connecté à 3 h ? »), et au prestataire un dossier complet pour agir vite. Le gérant est protégé sans y passer de temps, et le prestataire gagne un nouveau service à proposer à tous ses clients. Nexlog : tous vos logs, une alerte claire.

« 30 minutes » est un **objectif** tant que personne n'a chronométré une installation, et le mini-PC n'a pas encore été essayé. Le prestataire reçoit un dossier pour les alertes urgentes et celles que le gérant ne reconnaît pas, pas pour toutes.

### Trois façons de rendre le pitch plus fort

1. **Ouvrir sur un chiffre vérifié :** « L'an dernier, 39 % des petites et moyennes entreprises françaises ont connu un incident cyber. » Source : [baromètre France Num 2026](../01-besoin/cibles-et-marche.md#les-chiffres-du-besoin).
2. **Montrer au lieu d'expliquer :** afficher l'[alerte technique et le message de Nexlog](../../assets/captures/deux-versions.png) côte à côte, et demander à la salle laquelle elle comprend.
3. **Donner notre propre mesure :** le résultat du [test de lecture](../../outils/test-de-lecture/README.md), même petit, vaut mieux qu'un chiffre emprunté.

## Adapter au public

| Public | Rendus | Comment présenter Nexlog |
|---|---|---|
| Non-techniciens, investisseurs | J2, J3, J8 | Un service de surveillance qui prévient la bonne personne |
| Enseignants techniques | J4, J9 | Un mini-SIEM : agents, chiffrement, règles, corrélation |
| Les deux | J7 | Le service au cœur du rapport, la technique en annexe |

| Interlocuteur | Message |
|---|---|
| Prestataire | « Ajoutez une offre de cybersurveillance à vos contrats, sans recruter d'analyste. » |
| Dirigeant de PME | « Vous êtes prévenu quand il le faut, avec des mots simples. » |
| Informaticien seul | « Un outil qui vous dit quoi faire, pas seulement ce qui se passe. » |

## Questions probables du jury

**Et l'IA ?**
Choix volontaire. En pleine attaque, un non-expert a besoin d'une consigne fiable. Nos fiches sont écrites d'avance et relues.

**Pourquoi pas Wazuh ?**
Wazuh est fait pour des analystes. Nexlog est fait pour qu'un prestataire local suive de petits clients, et que le gérant comprenne. Il demande aussi une [machine bien plus modeste](../01-besoin/cibles-et-marche.md#qui-dautre-existe).

**Le prestataire voit des données personnelles ?**
Oui, il est sous-traitant au sens du RGPD. Il faut un contrat, et Nexlog ne lui envoie que le nécessaire.

**Vos chiffres sont-ils réels ?**
Ils viennent d'une simulation écrite par la même personne que les règles. Ils montrent que le moteur fonctionne ; seul un essai chez un client donnera le vrai taux de fausses alertes.

**Que se passe-t-il si le pirate arrête l'agent ?**
Nexlog signale l'arrêt, mais ne voit plus la suite.

**Un prestataire peut-il suivre tous ses clients sur un écran ?**
Non, et c'est voulu : réunir les clients au même endroit ferait sortir leurs données de l'entreprise. Chaque client garde son Nexlog chez lui. Quand l'un d'eux a besoin de lui, le prestataire reçoit un e-mail, puis ouvre le Nexlog de ce client.

**La loi NIS2 oblige-t-elle vos clients à s'équiper ?**
Les plus petits, en général non. Elle vient d'être [votée en France](../01-besoin/reglementation.md#nis2-en-france--où-en-est-on-), et ses décrets sont attendus. En revanche, les grandes entreprises concernées vont demander des garanties à leurs fournisseurs.

**Avez-vous utilisé une IA pour développer ?**
Répondre simplement oui, et dire où : l'historique public du prototype le montre. Par exemple : « Oui, une IA nous a aidés à écrire une partie du code et des documents. Le produit, lui, n'en contient aucune. Nous avons relu, essayé et mesuré, et chacun de nous peut vous expliquer sa partie. » **La dernière phrase doit être vraie** : s'y préparer avec la [visite du code](../02-technique/visite-du-code.md). Vérifier aussi les règles de l'IUT sur l'usage de l'IA.

## À vérifier avant de publier

- [ ] Bon logo pour le fond, couleurs et polices de la [charte](charte-graphique.md)
- [ ] Aucune promesse de conformité
- [ ] Chaque chiffre a sa source et sa limite ([Essais et mesures](../02-technique/essais-et-mesures.md))
- [ ] Ce qui est montré comme fait est vraiment fait ([Périmètre](../00-projet/perimetre.md))
- [ ] Relu par un membre qui ne l'a pas écrit
