---
titre: Prise en main
statut: en revue
maj: 2026-12-23
---

# Prise en main du prototype

Les commandes ci-dessous téléchargent la version publiée du prototype. L'étiquette `v0.2.0` existe sur GitHub ; en cas d'erreur 404, vérifier que la page [Releases](https://github.com/BaptisteMonteil/test-serveur-nexlog/releases) contient bien des fichiers.

## Voir la démonstration (5 minutes)

Sur une machine Linux 64 bits, sans rien installer :

```bash
curl -fsSLO https://github.com/BaptisteMonteil/test-serveur-nexlog/releases/latest/download/nexlog-linux-x86_64.tar.gz
tar -xzf nexlog-linux-x86_64.tar.gz
./nexlog/nexlog-serveur demo
```

Le terminal affiche une adresse, un identifiant et un mot de passe. Taper ensuite un numéro de 1 à 13 : l'attaque se déroule en direct dans l'interface. C'est la façon la plus simple de découvrir le produit et de répéter une démo.

## Installer un vrai serveur

**Il faut :** Debian 12, Debian 13 ou Ubuntu 24.04, 1 processeur, 512 Mo de mémoire, 10 Go de disque. Une VM convient.

```bash
curl -fsSL https://github.com/BaptisteMonteil/test-serveur-nexlog/releases/latest/download/installer.sh | sudo sh
```

1. Ouvrir l'adresse affichée. Le navigateur prévient que le certificat est inconnu : c'est normal, le serveur l'a fabriqué lui-même.
2. Entrer le code affiché dans le terminal.
3. Indiquer l'entreprise, ses horaires et qui prévenir, puis créer son compte.
4. Page **Machines**, **Ajouter une machine** : copier la commande et la coller sur l'ordinateur à surveiller, en administrateur.

| Port | Usage |
|---|---|
| 443 | Interface web |
| 80 | Renvoi vers 443 |
| 8443 | Réception des agents |

Sur OpenStack, autoriser ces ports dans le groupe de sécurité, **uniquement depuis le réseau du labo**. Ne pas ouvrir toute la machine à Internet.

Le guide complet (e-mails, mise à jour, sauvegarde, dépannage) : [INSTALLATION.md](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/INSTALLATION.md).

## Essayer pour de vrai

Le [plan d'essai](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/TESTS.md#plan-dessai-sur-votre-infrastructure) propose 18 actions : ce qui doit déclencher, ce qui doit rester silencieux, ce qui ne doit rien perdre. À faire sur des machines jetables, car certaines actions créent des comptes ou suppriment des points de restauration.

Noter chaque essai avec le [modèle de compte rendu de test](../../modeles/compte-rendu-test.md).
