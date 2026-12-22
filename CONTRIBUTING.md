# Modifier ce dépôt

## Le principe

1. Une information vit à **un seul endroit**. Ailleurs, on met un lien.
2. Une petite correction (faute, date, lien) peut aller directement sur `main`.
3. Un changement de fond passe par une branche et une *pull request* relue par un autre membre.
4. Une décision d'équipe s'écrit dans [decisions.md](docs/03-organisation/decisions.md), avec sa date et sa raison.
5. On sépare les faits des hypothèses. Une hypothèse porte la mention « à vérifier ».

## Au clic, sur github.com

1. Ouvrir la page à modifier, puis cliquer sur le crayon.
2. Modifier le texte. L'onglet **Preview** montre le résultat.
3. Cliquer sur **Commit changes** et décrire le changement en une ligne.
4. Pour un changement de fond, choisir **Create a new branch**, puis **Propose changes**.

## En ligne de commande

```bash
git clone https://github.com/BaptisteMonteil/doc-nexlog.git   # une seule fois
cd doc-nexlog
git pull                              # toujours avant de commencer
git switch -c planning-janvier        # une branche par sujet
# … modifier les fichiers …
git add .
git commit -m "Planning : décale la base de données d'une semaine"
git push -u origin planning-janvier   # puis ouvrir la pull request sur GitHub
```

Sur un PC de l'IUT, se déconnecter de GitHub avant de partir (`gh auth logout`).

## Écrire une page

Chaque page de `docs/` commence par son état :

```yaml
---
titre: Périmètre
statut: en revue      # brouillon | en revue | validé
maj: 2026-12-23
---
```

- **brouillon** : incomplet ;
- **en revue** : complet, mais pas encore validé par les quatre ;
- **validé** : relu et accepté par les quatre.

Changer la date `maj` à chaque modification de fond. Des modèles sont prêts dans [`modeles/`](modeles/).

## Ce qu'on ne met jamais ici

- mots de passe, jetons, clés privées, certificats, fichiers `.env` ;
- vrais journaux, plan d'adressage et comptes du labo ;
- adresses e-mail, téléphones ou autres données personnelles ;
- liens Canva ou Drive qui donnent un droit de modification.

Un secret envoyé par erreur reste dans l'historique, même après suppression. Il faut le **changer tout de suite**, puis prévenir l'équipe.
