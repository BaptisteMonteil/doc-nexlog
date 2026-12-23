---
titre: Réglementation
statut: en revue
maj: 2026-12-23
---

# Réglementation

La réglementation est un **argument d'appui**, pas le cœur du produit.

> **À dire :** « Vos clients, votre assureur et peut-être la loi vont vous demander des preuves : Nexlog vous aide à les fournir. »
>
> **À ne jamais dire :** « Nexlog vous rend conforme. »

| Texte | Qui est concerné | Ce que Nexlog apporte |
|---|---|---|
| **RGPD** | Toutes les structures qui traitent des données personnelles, TPE comprises | Détecter, dater et documenter une violation (articles 32 et 33) |
| **NIS2** | Surtout les entités d'au moins 50 salariés de certains secteurs, et indirectement leurs fournisseurs | Détection, gestion et signalement des incidents (articles 20, 21 et 23) |
| **Code des assurances**, article L. 12-10-1 | Les entreprises et les professionnels assurés contre les cyberattaques | Dater les faits et fournir la chronologie à joindre à la plainte |
| **ISO/IEC 27001:2022** | Personne n'y est obligé : norme volontaire | Journalisation (8.15), surveillance (8.16), horloges (8.17), incidents (5.24 à 5.28) |

## Délais de signalement

- **RGPD :** notification à la CNIL dans les 72 heures, sauf si la violation ne présente pas de risque pour les personnes.
- **NIS2 :** alerte précoce sous 24 heures, notification sous 72 heures, rapport final sous un mois.
- **Assurance :** plainte sous 72 heures après avoir pris connaissance de l'attaque, sinon l'assureur n'indemnise pas. Une pré-plainte ne suffit pas.

Ces délais sont résumés pour les clients dans la [fiche réflexe](../../outils/fiche-reflexe/fiche-reflexe.pdf).

## NIS2 en France : où en est-on ?

La loi « Résilience », qui transpose NIS2, a été [votée définitivement le 15 décembre 2026](https://www.vie-publique.fr/loi/295752-projet-de-loi-resilience-infrastructures-critiques-cybersecurite). Elle vise près de 15 000 organisations, contre 500 auparavant. Au 23 décembre, sa promulgation et ses décrets d'application sont encore attendus.

- **À dire au pitch :** « La loi vient d'être votée. Nos clients les plus petits n'y sont en général pas soumis, mais leurs donneurs d'ordre vont leur demander des preuves. »
- **À ne pas dire :** « NIS2 oblige les TPE à s'équiper. »
- Pour savoir si une entreprise est concernée : le [test officiel de l'ANSSI](https://messervices.cyber.gouv.fr/nis2).

## À revérifier avant chaque rendu

- [ ] La promulgation de la loi « Résilience », puis ses décrets : ce sont eux qui fixeront les mesures et le calendrier.
- [ ] Le « Digital Omnibus » européen, une proposition qui pourrait faire passer le délai du RGPD à 96 heures.
- [ ] La version en cours du ReCyF de l'ANSSI : 2.5 au 17 mars 2026, encore un document de travail.
- [ ] Le coût d'une cyberattaque pour une PME : ne plus citer les 466 000 € de l'oral J1, qui viennent d'un blog sans source. En attendant mieux, utiliser les [chiffres sourcés](cibles-et-marche.md#les-chiffres-du-besoin).

## Nexlog traite lui-même des données personnelles

Les journaux contiennent des noms de comptes, des adresses et des heures de connexion. Il faut donc :

- prévenir les salariés, et consulter le CSE s'il existe ;
- fixer une durée de conservation ;
- signer un contrat de sous-traitance entre l'entreprise et le prestataire (article 28 du RGPD) ;
- n'envoyer au prestataire que le nécessaire.
