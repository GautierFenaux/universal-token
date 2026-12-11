# Jalon 1 : Problème, terrain et marché

> Projet **Universal Token** · Groupe 1 · Rendu le 11 décembre 2026 · tag `jalon-1`

## 1. Énoncé en deux phrases

**Problème.** Les joueurs de jeux de cartes à collectionner ont du mal à représenter et à suivre les jetons créés en cours de partie, parce que les jetons officiels ne couvrent pas tous les cas (jetons manquants ou copies, jetons propres à une seule carte) et qu'ils improvisent avec des dés, du papier ou des objets ce qui rend le plateau illisible : **6 joueurs sur 13 interrogés ont déjà perdu le fil d'une partie ou manqué une action**.

**Solution.** Universal Token est un jeton physique open source à écran e-ink posé sur la table qui affiche n'importe quel jeton de plusieurs jeux de cartes ainsi que ses caractéristiques, à partir d'une application mobile qui pilote cet écran.

## 2. Preuves terrain

**Qui, combien.** Entre le 11 novembre et le 9 décembre 2026 : **13 réponses** à un questionnaire en ligne (12 jouent à Magic, 3 à Riftbound, 1 à Yu-Gi-Oh!) et **4 entretiens** : Hugues Quentin (développeur web chez NXO, joueur de Magic), Pierre-Louis (créateur de contenu TCG, chaîne Val & PL, joueur de Riftbound), Elise Masson (professeure, joueuse débutante de Magic) et Valentin Bodart (joueur de Magic et Riftbound).

**Ce qui confirme le problème.**
- **Tout le monde bricole** : 12 sur 13 utilisent des jetons officiels, mais aussi des dés (9), des objets sous la main (7) ou une ardoise (4).
- **8 répondants sur 12** ont des difficultés avec les jetons, et **6 sur 13** ont déjà perdu le fil d'une partie.
- Les entretiens le confirment : Hugues peine avec les jetons « copie », PL veut toujours avoir les bons jetons sous la main, Elise « n'a jamais les bons jetons, ou pas assez ».

**Ce qui contredit nos hypothèses.**
- **Les adversaires souffrent aussi** : Elise, débutante, n'arrive pas à lire le plateau quand ses adversaires représentent plusieurs cartes avec un seul jeton et des dés. Notre carte des parties prenantes les classait « moins concernés ».
- **Tout le monde ne veut pas d'électronique** : Valentin préfère ses ardoises effaçables aux « gadgets », et un répondant rejette « une énième application ». L'application devra rester très légère.
- **Le prix** : les répondants annoncent **5 à 20 € par carte**, alors que LYNX a levé près de 99 000 € avec une contribution moyenne d'environ 120 €.
- **Un besoin limité à certains jeux** : il se concentre sur Magic et Riftbound ; le seul joueur de Yu-Gi-Oh! ne le ressent pas.

Synthèse complète et liens : [preuves-terrain.md](preuves-terrain.md) · [notes d'entretiens](notes-entretien.md) · [résultats du questionnaire](questionnaire-resultats.md).

## 3. Carte des parties prenantes

![Carte des parties prenantes](parties-prenantes.drawio.svg)

Source : [`parties-prenantes.drawio`](parties-prenantes.drawio)

## 4. Paysage concurrentiel

### Matrice de positionnement

![Matrice de positionnement concurrentiel](matrice-concurrence.svg)

Source : [`matrice-concurrence.drawio`](matrice-concurrence.drawio)

```mermaid
quadrantChart
    title Universal Token : positionnement concurrentiel
    x-axis Spécifique (1 jeton = 1 carte) --> Universel (tous les jetons, plusieurs jeux)
    y-axis Lisibilité faible --> Lisibilité forte
    quadrant-1 Zone cible
    quadrant-2 Lisible mais limité
    quadrant-3 Ni l'un ni l'autre
    quadrant-4 Universel mais confus
    Statu quo: [0.85, 0.20]
    Jetons officiels: [0.10, 0.85]
    Ultra Pro effaçables: [0.72, 0.48]
    Applis mobiles: [0.82, 0.35]
    LYNX e-ink: [0.62, 0.80]
    Wyldcard: [0.45, 0.72]
    Universal Token: [0.92, 0.92]
```

**Pourquoi ces axes ?** Ce sont les deux douleurs remontées par le questionnaire :
- **Couverture des jetons** : jetons manquants, jetons « copie », jetons créés par une seule carte.
- **Lisibilité à la table** : 46 % des répondants ont déjà eu du mal à suivre une partie ou ont manqué une action.

*Positions estimées par l'équipe, à confirmer en entretien.*

### Tableau comparatif

| # | Alternative | Type | Couverture des jetons | Lisibilité à la table | Multi-jeux | Prix indicatif | Open source | Limite principale |
|---|---|---|---|---|---|---|---|---|
| 1 | **Statu quo** : dés, papier, objets | Physique | Totale (on improvise) | Faible | Oui | ~0 € | — | Plateau illisible, actions oubliées |
| 2 | **Jetons officiels** Wizards of the Coast (boosters) | Physique | Partielle, 1 jeton = 1 carte | Forte | Non | Inclus dans les boosters | Non | Jetons manquants, pas de copies, pas d'état |
| 3 | **Jetons effaçables Ultra Pro** (cadre + feutre) | Physique | Large (on écrit dessus) | Moyenne | Magic | ~6-9 $ les 20 (feutre inclus) | Non | Manuscrit, peu lisible, pas d'illustration |
| 4 | **Applis mobiles** (MTG Token Tracker, Tripling Season) | Numérique | Large | Faible | Non | Gratuit ou quelques € [à vérifier] | Non (aucun dépôt public trouvé) | Hors du plateau : téléphone à côté du jeu |
| 5 | **LYNX e-ink token** (Kickstarter) | Électronique e-ink | Magic seulement, 17 jetons | Forte | Non | ~120 € (contribution moyenne Kickstarter : 823 contributeurs, 98 803 €) | Non | **Concurrent direct** : mono-jeu, fermé |
| 6 | **Wyldcard** | Électronique e-paper sur socle | Aucun contenu jetons | Forte | Plateforme générique | Devkit [prix à vérifier] | Oui : code AGPL-3.0 + schémas matériels publiés [licence à confirmer sur le dépôt] | Plateforme sans base de jetons |

**Hors matrice, brique réutilisable :** [Cockatrice Magic-Token](https://github.com/Cockatrice/Magic-Token), base libre (Unlicense) de tous les jetons Magic et des cartes qui les créent. C'est une piste pour **contribuer** plutôt que recréer nos données. ⚠ Les illustrations restent la propriété de Wizards of the Coast.

*Sources du tableau :* [Ultra Pro Erasable Tokens (Miniature Market)](https://www.miniaturemarket.com/mtg-erasable-tokens-20-upr19404.html) · [LYNX sur Kicktraq](https://kicktraq.com/projects/lynxteam/electronic-e-ink-token-for-magic-the-gathering/) · [Wyldcard (dépôt public)](https://github.com/jonahss/wyldcard-public) · [Wyldcard DevKit (Crowd Supply)](https://www.crowdsupply.com/wyldcard/wyldcard-devkit) · [Tripling Season (App Store)](https://apps.apple.com/us/app/-/id6560103966) · [MTG Token Tracker (App Store)](https://apps.apple.com/us/app/id6755075330) · [Cockatrice Magic-Token (licence Unlicense)](https://github.com/Cockatrice/Magic-Token). Relevés le 9 décembre 2026.

### Conclusion : créer ou contribuer ?

Aucune alternative n'est à la fois universelle (tous les jetons, plusieurs jeux) et lisible sur la table : LYNX, le plus proche, est fermé et limité à Magic. Nous **créons un nouveau projet** pour le jeton physique, son firmware et son appli. Pour les données, nous **contribuons** à Cockatrice Magic-Token au lieu de construire une base concurrente, et nous évaluons Wyldcard comme base matérielle si sa licence le permet.

## 5. Audit des coûts

Le jeton retenu est une petite liseuse e-paper **avec batterie, pilotée en Bluetooth par notre application**. Un prototype coûte **environ 41 €** de pièces (écran 4,2 pouces sur une carte Seeed XIAO ePaper EN05), et nous demandons à l'école **environ 62 €**, port, TVA et imprévus compris. En série sur 1 000 unités, le matériel reviendrait à **12 à 22 € par jeton**, soit un prix de vente de 30 à 60 € : au-dessus des 5 à 20 € annoncés au questionnaire, mais loin des 120 € de LYNX. Une version sans batterie alimentée par NFC a été étudiée puis écartée (module fermé, mise à jour lente, téléphones Samsung, Google et Sony incompatibles).

Détail, hypothèses et sources : [audit-cout.md](audit-cout.md).

## Déclaration d'usage de l'IA

Nous avons utilisé Claude (Anthropic, via Claude Code) pour structurer ce README, analyser les réponses au questionnaire, reformuler les textes, convertir la matrice en Mermaid et rechercher les prix, licences et sources des concurrents et des composants (sources citées). L'IA n'a interrogé aucun utilisateur : le questionnaire, les entretiens, les schémas et les choix de positionnement sont ceux de l'équipe, qui a relu et vérifié l'ensemble.

## Contribution et regard critique

- [Gautier Fenaux](fenaux-gautier-contribution-critique.md)
- [Makhtar Diouf](diouf-makhtar-contribution-critique.md)
- [Hugo Soares](soares-hugo-contribution-critique.md)
- [Thibaut Resse](resse-thibaut-contribution-critique.md)
