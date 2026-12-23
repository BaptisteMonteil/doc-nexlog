---
titre: Console du prestataire
statut: brouillon
maj: 2026-12-23
---

# Console du prestataire

Notre client principal est un prestataire avec des dizaines d'entreprises. Aujourd'hui, il lui faut ouvrir un Nexlog par client. La console montre tous ses clients sur un écran et met en haut ceux qui ont besoin de lui.

![Maquette de la console](../../assets/captures/console-prestataire.png)

La [maquette](../../outils/console-prestataire/index.html) est cliquable ([comment l'ouvrir](../../outils/README.md#ouvrir-un-outil)). Le bouton **Faire arriver une alerte** joue une attaque en direct, utile pendant un pitch. Il faut dire que c'est une maquette : rien n'est relié à un vrai serveur.

## Quatre principes

1. **Le client appelle, jamais l'inverse.** Chaque serveur Nexlog envoie un petit résumé à la console. Aucun port à ouvrir chez le client.
2. **La console ne commande rien.** Elle ne peut ni fermer une alerte, ni agir sur une machine. Si elle est piratée, les clients ne le sont pas.
3. **Elle ne reçoit que le nécessaire.** Ni compte, ni adresse, ni commande. Le détail reste chez le client.
4. **Le silence n'est jamais vert.** Un client qui n'écrit plus s'affiche « Muet », pas « Tranquille ».

```mermaid
flowchart LR
    subgraph A["Client A"]
        SA["Serveur Nexlog"]
    end
    subgraph B["Client B"]
        SB["Serveur Nexlog"]
    end
    subgraph P["Prestataire"]
        C["Console"]
        T["Technicien"]
    end
    SA -- "résumé chaque minute" --> C
    SB -- "résumé chaque minute" --> C
    C -- "« pris en charge par… »" --> SA
    C --> T
    T -- "liaison sécurisée, si besoin du détail" --> SA
```

## Le message envoyé

Une fois par minute, et tout de suite après une nouvelle alerte :

```json
{
  "format": 1,
  "envoye": "2027-03-02T08:37:15Z",
  "version": "0.3.0",
  "alertes": [
    { "id": 128, "regle": "NX-PRO-10", "niveau": 2, "score": 96, "machine": "PC-COMPTA",
      "debut": "2027-03-02T08:37:12Z", "statut": "nouvelle", "reponse": "" }
  ],
  "machines": { "total": 7, "active": 6, "eteinte": 1, "absente": 0, "muette": 0, "arretee": 0 },
  "systeme": { "disque_libre_pourcent": 62, "courriels_en_erreur": 0, "archives_ok": true }
}
```

Le client n'écrit pas son nom : la console le reconnaît à son certificat. Elle ne reçoit pas non plus de phrase : elle retrouve le titre de l'alerte grâce au numéro de la règle.

| Donnée | Existe déjà ? |
|---|---|
| Alertes ouvertes, niveau, statut, réponse, machines | Oui, dans `/api/synthese` (les quatre premières seulement) |
| État des machines, disque, e-mails en erreur | Oui, dans `/api/synthese` |
| Règle et score de chaque alerte | Oui, dans `/api/alertes` |
| Version et état des archives | À ajouter au résumé |

## Pourquoi ces choix

- **Un seul programme.** `nexlog-serveur console` serait un mode de plus du serveur, pas un second logiciel. Le certificat par machine, le jeton d'ajout et l'interface existent déjà : on les réutilise.
- **SQLite suffit.** Cinquante clients qui écrivent une fois par minute font moins d'une écriture par seconde. Le prototype en a tenu [63 000](../02-technique/essais-et-mesures.md). PostgreSQL ne deviendrait utile que si la console gardait tous les journaux, ce que le principe 3 exclut.
- **Une seule réponse de la console** : « pris en charge par Info Proximité ». C'est un texte court, affiché tel quel. Il rassure le gérant, et ne peut rien déclencher.

## Découpage proposé

| Tâche | Contenu | C'est fini quand… | Proposition |
|---|---|---|---|
| C1 | Le serveur du client prépare le résumé et l'envoie, avec reprise après coupure | Une coupure d'une heure ne perd aucune alerte ouverte | Tancrède |
| C2 | Ajout d'un client par jeton et certificat | Un faux client est refusé, un client retiré l'est aussitôt | Tancrède |
| C3 | La console range le dernier résumé et signale les clients muets | Un serveur éteint passe à « Muet » en moins de 10 minutes | Baptiste |
| C4 | La page, d'après la maquette | Quatre écrans : aujourd'hui, parc, fiche d'un client, téléphone | Eloi |
| C5 | « Je m'en occupe » remonte chez le client | Le gérant lit le nom du prestataire en moins de deux minutes | Eloi, Tancrède |
| C6 | Essais avec trois clients de démonstration | Une alerte rouge arrive en moins de 10 secondes ; aucun nom de compte dans la base de la console | Aurélien |

C'est **la partie que l'équipe peut écrire elle-même de bout en bout**, et donc défendre sans hésiter au J9. Commencer par C1 et C3 avec un seul client, puis montrer le résultat aux autres avant de continuer.

## À décider

- [ ] Le nom de la machine est-il une donnée personnelle quand il contient un prénom (« PC-MARIE ») ? Prévoir un surnom.
- [ ] Où vit la console : sur un serveur du prestataire, ou chez un hébergeur choisi par lui ?
- [ ] Contrat : le prestataire est sous-traitant au sens de l'article 28 du RGPD. Une clause doit citer la console.
