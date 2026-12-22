---
titre: Détection et alertes
statut: en revue
maj: 2026-12-23
---

# Détection et alertes

L'objectif : prévenir pour les vraies attaques, se taire le reste du temps. Après dix fausses alertes, plus personne ne lit la onzième.

## Du score à la bonne personne

Chaque règle a une gravité de départ sur 100. L'heure, la machine, le compte et les habitudes l'augmentent ou la diminuent.

| Score | Niveau | Qui est prévenu |
|---|---|---|
| Moins de 15 | Écarté | Personne ; la raison reste consultable |
| 15 à 39 | 🟢 Information | Personne ; visible dans l'interface |
| 40 à 69 | 🟠 Question | L'entreprise, avec une question simple |
| 70 à 100 | 🔴 Urgent | L'entreprise et le prestataire, tout de suite |

Après « Non, je ne sais pas », le prestataire est prévenu immédiatement. Sans réponse, il l'est au bout de 4 heures.

## Les 49 règles

| Famille | Exemples | Règles |
|---|---|---|
| Connexions | Mots de passe essayés en série, connexion hors horaires | 8 |
| Comptes | Compte créé, ajouté aux administrateurs | 6 |
| Droits | Échecs répétés avec sudo, commande dangereuse | 4 |
| Programmes | Script PowerShell caché, vol de mots de passe | 12 |
| Protection | Journal effacé, antivirus coupé, agent arrêté, rançongiciel | 12 |
| Réglages et matériel | Fichier sensible modifié, clé USB inconnue | 4 |
| Autres | Scénarios d'attaque et règles internes à Nexlog | 3 |

La liste complète, avec MITRE ATT&CK et ISO 27001 : [REGLES.md](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/REGLES.md). Pour écrire une règle : [DETECTION.md](https://github.com/BaptisteMonteil/test-serveur-nexlog/blob/main/docs/DETECTION.md#écrire-une-règle).

## Ce qui évite les fausses alertes

- **Seuils :** une faute de frappe ne compte pas, dix échecs en cinq minutes oui.
- **Habitudes :** la sauvegarde qui se connecte chaque nuit devient normale après trois jours différents.
- **Regroupement :** mille essais du même robot font une seule alerte.
- **Réponses :** après « Oui, c'est nous », la même question n'est plus posée pendant 30 jours.
- **Intervention :** « Je vais intervenir » met en sourdine ce qui est normal pendant des travaux.
- **Exceptions :** par règle, machine, compte ou adresse, avec une date de fin.

Les signes les plus graves, comme la suppression des sauvegardes, ne peuvent pas être mis en sourdine.

## Écrire une alerte

Chaque règle porte une fiche en quatre blocs :

1. **Que s'est-il passé ?**
2. **Pourquoi c'est important ?**
3. **Que faire maintenant ?** Trois gestes au plus.
4. **Quand appeler un expert ?**

![Une alerte dans le prototype](../../assets/captures/alerte.png)

Règles de rédaction :

| On écrit | On évite |
|---|---|
| « Quelqu'un essaie de deviner un mot de passe » | « Attaque par force brute détectée » |
| « Prévenez votre prestataire » | « Il est recommandé d'envisager une remédiation » |
| Une seule question par message | Une liste de vérifications techniques |
| La machine, l'heure, le compte réels | Un identifiant d'événement au premier niveau |

L'e-mail reçu par le gérant :

![E-mail envoyé au gérant](../../assets/captures/e-mail.png)

Les noms et adresses des captures appartiennent à une entreprise fictive.
