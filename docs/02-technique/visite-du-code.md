---
titre: Visite du code
statut: en revue
maj: 2026-12-23
---

# Visite du code

Le jury du POC (J9) peut demander à n'importe lequel d'entre nous d'expliquer une partie du code. Cette page sert à s'y préparer. Elle suit le prototype [0.2.0](https://github.com/BaptisteMonteil/test-serveur-nexlog/tree/v0.2.0), en Rust.

## Quatre morceaux

| Morceau | Rôle | Taille |
|---|---|---|
| `crates/agent` | Installé sur chaque machine : lit, trie, envoie | 3 300 lignes |
| `crates/serveur` | Reçoit, analyse, prévient, affiche | 10 700 lignes |
| `crates/commun` | Ce que l'agent et le serveur partagent : la forme des messages | 400 lignes |
| `crates/simulateur` | Fausses machines, pour les mesures | 800 lignes |

S'y ajoutent `web/` (l'interface, 2 300 lignes) et `regles/` (49 fichiers lisibles sans savoir programmer). **Commencer par une règle**, par exemple [NX-CON-05](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/regles/connexions/NX-CON-05.yml).

## Suivre une ligne de journal

Il est 3 h 12. Quelqu'un ouvre une session sur PC-COMPTA. Voici son trajet jusqu'à l'e-mail du gérant.

| Étape | Ce qui se passe | Où regarder |
|---|---|---|
| 1. Lire | L'agent reçoit la nouvelle ligne du système | [`agent/linux/journal.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/agent/src/linux/journal.rs#L166), [`agent/windows/evenements.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/agent/src/windows/evenements.rs#L87) |
| 2. Trier | Ce qui ne sert à aucune règle reste sur la machine | [`agent/filtre.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/agent/src/filtre.rs#L108) |
| 3. Envoyer | Un petit paquet part au bout de 1,5 seconde. L'agent n'avance dans le journal **qu'après la réponse du serveur** | [`agent/envoi.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/agent/src/envoi.rs#L89) |
| 4. Reconnaître | Le serveur vérifie le certificat de la machine | [`serveur/agents_api.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/agents_api.rs#L45) |
| 5. Écrire | Un seul fil d'exécution écrit dans la base, puis répond « reçu » | [`serveur/fil.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/fil.rs#L28) |
| 6. Dédoublonner | Un événement déjà vu est ignoré grâce à son numéro | [`moteur/mod.rs`, `traiter`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/mod.rs#L447) |
| 7. Traduire | « 4624 » ou « Accepted password » deviennent la même action : `connexion_ok` | [`moteur/normaliser.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/normaliser.rs#L9) |
| 8. Comparer | Chaque règle active regarde l'événement | [`moteur/regles.rs`, `evaluer`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/regles.rs#L1000) |
| 9. Noter | Le score part de la règle, puis monte ou baisse avec le contexte : nuit, machine importante, habitude… | [`moteur/mod.rs`, `declencher`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/mod.rs#L723) |
| 10. Décider | Trop faible ou déjà confirmé : écarté, avec la raison. Sinon, l'alerte est créée ou rejoint un incident en cours | [`retenir`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/mod.rs#L946), [`rattacher`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/mod.rs#L971) |
| 11. Prévenir | L'e-mail est composé à partir de la fiche de la règle | [`serveur/courrier.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/courrier.rs#L263) |
| 12. Écouter | Le gérant répond « Oui, c'est nous » : l'habitude est retenue. Sans réponse en 4 h, le prestataire est prévenu | [`web/reponse.rs`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/web/reponse.rs#L177), [`escalader`](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/crates/serveur/src/moteur/mod.rs#L1288) |

## Dix questions que le jury peut poser

| Question | Réponse courte | À relire |
|---|---|---|
| Que se passe-t-il si le réseau tombe ? | L'agent garde sa place dans le journal du système et reprend au même endroit. Limite : si le journal a tourné entre-temps, le plus ancien est perdu | `agent/envoi.rs`, `agent/etat.rs` |
| Et si un paquet arrive deux fois ? | Chaque événement a un numéro. Déjà vu, il est ignoré | `traiter` |
| Comment une machine prouve-t-elle qui elle est ? | Par un certificat à elle, obtenu contre un jeton limité dans le temps et en nombre d'usages. Sa clé privée ne quitte jamais la machine | `serveur/pki.rs`, `agents_api.rs` |
| Un serveur Nexlog piraté commande-t-il les PC ? | Non : l'agent n'exécute aucun ordre. Mais le pirate lirait les journaux, qui contiennent des noms et des adresses | `agent/main.rs` |
| Comment évitez-vous les fausses alertes ? | Seuils, habitudes, contexte, réponses déjà données. Chaque alerte écartée garde sa raison | `declencher`, `retenir` |
| Un pirate peut-il devenir une habitude ? | Pas en une nuit : il faut trois jours différents, sans alerte ouverte, ou un « Oui » du gérant | `moteur/habitudes.rs` |
| Comment reliez-vous plusieurs signes ? | Même adresse, même compte ou même machine, dans les quatre heures. Trois étapes d'attaque différentes font une alerte rouge | `rattacher`, `reevaluer` |
| Peut-on effacer ses traces dans les archives ? | Pas sans que cela se voie : chaque archive dépend de la précédente, et l'e-mail hebdomadaire emporte la dernière empreinte hors du serveur | `serveur/entretien.rs` |
| Pourquoi pas PostgreSQL ? | Un seul programme écrit, sur une seule machine : SQLite est fait pour cela, sans rien à administrer | [Architecture](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/v0.2.0/docs/ARCHITECTURE.md#pourquoi-ces-choix) |
| Qui a écrit ce code ? | Dire la vérité, simplement : voir [le discours](../04-communication/discours.md#questions-probables-du-jury) | L'historique Git, public |

## Un exercice chacun

Compter une à deux heures. Le répartir autrement si les [rôles](../00-projet/equipe-roles.md) changent.

| Qui | Exercice | C'est réussi quand… |
|---|---|---|
| Baptiste | **Suivre un certificat.** Ajouter une machine, puis la retirer depuis l'interface et regarder ce que l'agent écrit dans son journal | Il explique au tableau qui signe quoi, et ce qui se passe si on vole la base |
| Tancrède | **Couper le réseau.** Arrêter le serveur dix minutes, se connecter plusieurs fois à la machine surveillée, relancer | Il retrouve toutes les connexions dans la page Journaux, et explique pourquoi |
| Aurélien | **Écrire une règle.** Partir d'une [règle complémentaire](../../outils/regles-complementaires/README.md), l'adapter, la vérifier, la déclencher | L'alerte apparaît, et il justifie le score choisi |
| Eloi | **Réécrire une fiche.** Prendre l'alerte la moins bien comprise au [test de lecture](../../outils/test-de-lecture/README.md) et refaire ses phrases | Deux personnes hors informatique la comprennent du premier coup |

Ensuite, chacun explique son morceau aux trois autres en cinq minutes, sans notes. **Puis on échange les morceaux** : si une personne manque le 16 juin, une autre doit pouvoir la remplacer.
