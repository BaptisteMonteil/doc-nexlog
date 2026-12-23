---
titre: Règles complémentaires
statut: en revue
maj: 2026-12-23
---

# Règles complémentaires

Six règles à ajouter aux 49 du prototype 0.2.0. Elles suivent le même format et s'installent sans toucher au code.

| Règle | Ce qu'elle voit | Ce qu'elle déclenche |
|---|---|---|
| [NX-PLUS-01](NX-PLUS-01.yml) | Quelqu'un essaie un **compte piège**, qui n'appartient à personne | 🔴 Dès le premier essai |
| [NX-PLUS-02](NX-PLUS-02.yml) | AnyDesk, TeamViewer, RustDesk ou un équivalent **installé pour la première fois**. C'est l'outil des faux dépanneurs | 🟠 Une question, puis plus rien si la réponse est « Oui, c'est nous » ; 🔴 la nuit, sur un serveur |
| [NX-PLUS-03](NX-PLUS-03.yml) | Une commande **ouvre le bureau à distance** de Windows | 🟠 Une question ; 🟢 l'administrateur habituel, en journée |
| [NX-PLUS-04](NX-PLUS-04.yml) | Un PC est réglé pour **relayer des connexions** vers un autre (`netsh portproxy`) | 🟠 Une question ; 🔴 la nuit, par un inconnu |
| [NX-PLUS-05](NX-PLUS-05.yml) | Une commande demande à Microsoft Defender d'**ignorer un dossier ou un programme** | 🟠 Une question ; 🟢 l'administrateur habituel, en journée ; 🔴 un inconnu, la nuit |
| [NX-PLUS-06](NX-PLUS-06.yml) | Quelqu'un **arrête la sauvegarde** (Veeam, Acronis…), comme avant un rançongiciel | 🟢 Le prestataire en journée, 🟠 un inconnu en journée, 🔴 un inconnu la nuit |

## Le compte piège, essayé pour de vrai

Le 23 décembre, sur Ubuntu 24.04, avec le vrai serveur, le vrai agent et un vrai service SSH : une personne se trompe de mot de passe puis entre normalement, et rien ne se passe. Un intrus essaie **une seule fois** le compte piège : les deux e-mails partent environ deux secondes plus tard.

![L'alerte du compte piège](../../assets/captures/compte-piege.png)

## Installer

1. Copier les six fichiers `.yml` dans `/etc/nexlog/regles/`.
2. Dans `NX-PLUS-01.yml`, remplacer les deux `exemple-leurre` par le nom du compte piège de ce client.
3. Vérifier, puis redémarrer :

```bash
sudo nexlog-serveur regles          # doit annoncer 55 règles valides, dont 6 du dossier
sudo systemctl restart nexlog-serveur
```

Pour retirer une règle, supprimer son fichier et redémarrer.

## Préparer le compte piège

Le nom doit paraître utile sans ressembler à celui d'un collègue, par exemple « svc- » suivi d'un service crédible. **Un nom différent par client, et jamais dans ce dépôt public.**

| Réglage | Valeur | Pourquoi |
|---|---|---|
| Compte | Activé | Désactivé, il déclenche une autre règle, moins grave |
| Mot de passe | Long, aléatoire, noté nulle part | Personne ne doit pouvoir s'en servir |
| Droits | Aucun groupe particulier | Un pirate n'y gagne rien |
| Heures de connexion | Aucune | Même avec le bon mot de passe, l'entrée est refusée |

```powershell
# Windows, en administrateur : le mot de passe est demandé, puis les heures sont vidées
net user NOM-DU-PIEGE * /add
net user NOM-DU-PIEGE /times:
```

```bash
# Linux : un compte sans terminal, avec un mot de passe aléatoire
sudo useradd -m -s /usr/sbin/nologin NOM-DU-PIEGE
echo "NOM-DU-PIEGE:$(openssl rand -base64 30)" | sudo chpasswd
```

Prévenir le prestataire : s'il teste lui-même ce compte, il recevra une alerte rouge.

## Ce que donnent les essais

| Essai | Résultat |
|---|---|
| Lecture des règles par le serveur | 55 valides, dont ces 6 |
| Commandes dangereuses | 20 reconnues sur 20 |
| Commandes ordinaires proches | 21 ignorées sur 21 |
| 270 jours simulés, avec des gestes de maintenance en plus | Toujours 9 questions, comme sans ces règles |
| Attaques simulées, anciennes et nouvelles | 51 reconnues sur 51. Sans ces règles, les 12 nouvelles passent inaperçues |

Même limite que pour le prototype : les règles, l'activité et les attaques simulées ont le même auteur. Voir [Essais et mesures](../../docs/02-technique/essais-et-mesures.md).

## Ce qu'elles ne voient pas

- **Un AnyDesk portable**, lancé sans être installé : l'agent 0.2.0 ne transmet que le lancement d'une liste fixe de programmes. Il faut l'allonger ([amélioration n° 12](../../docs/05-ameliorations/README.md)).
- **Un arrêt de sauvegarde fait à la souris**, dans la fenêtre des services : il ne passe pas par une commande.
- **Le compte piège sur une machine sans agent**, sauf s'il s'agit d'un compte du domaine et que le contrôleur est surveillé.
- **Une commande sous Windows si l'audit a été coupé** : les règles 3 à 6 lisent les commandes lancées, que l'installation de l'agent fait noter à Windows. La règle 2 lit un journal actif par défaut.
