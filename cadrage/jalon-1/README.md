# Jalon 1 : Problème, terrain et marché

> Projet **Universal Token** · Groupe [N°1] · Rendu le 11 décembre 2026 · tag `jalon-1`

## 1. Énoncé en deux phrases

**Problème.** Les joueurs de jeux de cartes à collectionner (Magic: The Gathering en tête, surtout en Commander entre amis) ont du mal à représenter et à suivre les jetons créés en cours de partie, parce que les jetons officiels ne couvrent pas tous les cas (jetons manquants ou copies, jetons propres à une seule carte) et qu'ils improvisent avec des dés, du papier ou des objets ce qui rend le plateau illisible : **46 % des répondants à notre questionnaire (13 réponses) ont déjà eu du mal à suivre une partie ou ont manqué une action**.

**Solution.** Universal Token est un jeton physique open source à écran e-ink posé sur la table qui affiche n'importe quel jeton de plusieurs jeux de cartes ainsi que son état, à partir d'une base de données de jetons ouverte.

## 2. Preuves terrain

**Qui, combien.** Questionnaire en ligne anonyme auprès de joueurs : **13 réponses**, dont 12 jouent surtout à Magic (3 à Riftbound, 1 à Yu-Gi-Oh!). [Résultats détaillés](questionnaire-resultats.md).

**Ce qui confirme le problème.**
- **Tout le monde bricole** : 12 sur 13 utilisent des jetons officiels, mais aussi des dés (9), des objets sous la main (7), des jetons imprimés (5) ou une ardoise (4). Les jetons officiels ne suffisent pas.
- **8 sur 12 (67 %)** déclarent des difficultés avec les jetons : « je n'ai jamais les bons jetons… ou alors pas assez », jetons « copie », jetons créés par une seule carte.
- **6 sur 13 (46 %)** ont déjà eu du mal à suivre une partie ou manqué une action à cause d'un plateau désorganisé.
- **8 sur 9** se disent intéressés ou ouverts à une carte électronique de jetons.

**Ce qui contredit nos hypothèses.**
- **Prix** : le prix acceptable va de **5 à 20 €, médiane 15 €**, et personne ne va au-delà de 30 €. LYNX, notre concurrent le plus proche, coûte environ 120 €. Un jeton e-ink à moins de 20 € est un vrai défi de coût, ou il faut viser un autre modèle (prix par deck, kit à monter soi-même).
- **Pas d'appli obligatoire** : un répondant rejette le produit à cause d'« une énième application » sur son téléphone. LYNX en impose une, nous devons l'éviter.
- **Le problème n'est pas universel** : 7 sur 13 n'ont jamais perdu le fil d'une partie, et 4 sur 12 ne ressentent pas ou peu de difficulté avec les jetons.

**Limites.** 13 réponses, presque uniquement des joueurs de Magic, sans entretien approfondi : ce sont des signaux, pas une preuve de marché. Dépense médiane en accessoires : environ 50 € par an.

## 3. Carte des parties prenantes

![Carte des parties prenantes](parties-prenantes.svg)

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
| 5 | **LYNX e-ink token** (Kickstarter) | Électronique e-ink | Magic seulement, 17 jetons | Forte | Non | ~120 € (contribution moyenne Kickstarter : 300 contributeurs, ~36 700 €) | Non | **Concurrent direct** : mono-jeu, appli requise |
| 6 | **Wyldcard** | Électronique e-paper sur socle | Aucun contenu jetons | Forte | Plateforme générique | Devkit [prix à vérifier] | Oui : code AGPL-3.0 + schémas matériels publiés [licence à confirmer sur le dépôt] | Plateforme sans base de jetons |

**Hors matrice, brique réutilisable :** [Cockatrice Magic-Token](https://github.com/Cockatrice/Magic-Token), base libre (Unlicense) de tous les jetons Magic et des cartes qui les créent. C'est une piste pour **contribuer** plutôt que recréer nos données. ⚠ Les illustrations restent la propriété de Wizards of the Coast.

*Sources du tableau :* [Ultra Pro Erasable Tokens (Miniature Market)](https://www.miniaturemarket.com/mtg-erasable-tokens-20-upr19404.html) · [LYNX sur Kicktraq](https://kicktraq.com/projects/lynxteam/electronic-e-ink-token-for-magic-the-gathering/) · [Wyldcard (dépôt public)](https://github.com/jonahss/wyldcard-public) · [Wyldcard DevKit (Crowd Supply)](https://www.crowdsupply.com/wyldcard/wyldcard-devkit) · [Tripling Season (App Store)](https://apps.apple.com/us/app/-/id6560103966) · [MTG Token Tracker (App Store)](https://apps.apple.com/us/app/id6755075330) · [Cockatrice Magic-Token (licence Unlicense)](https://github.com/Cockatrice/Magic-Token). Relevés le 9 décembre 2026.

### Conclusion : créer ou contribuer ?

Aucune alternative n'est à la fois universelle (tous les jetons, plusieurs jeux) et lisible sur la table : LYNX, le plus proche, est fermé et limité à Magic. Nous **créons un nouveau projet** pour le jeton physique, son firmware et son appli. Pour les données, nous **contribuons** à Cockatrice Magic-Token au lieu de construire une base concurrente, et nous évaluons Wyldcard comme base matérielle si sa licence le permet.

## 5. Audit des coûts

Le jeton est une petite liseuse e-paper **avec batterie, pilotée en Bluetooth par notre application** : le joueur choisit le jeton et ses valeurs sur son téléphone, et l'image arrive à distance. Un prototype coûte **environ 41 €** avec un écran 4,2 pouces (30 € en 2,9 pouces), grâce à une carte tout-en-un (Seeed XIAO ePaper EN05). En série sur 1 000 unités, le matériel reviendrait à **12 à 22 € par jeton**, soit un prix de vente de 30 à 60 €. C'est au-dessus des 5 à 20 € annoncés dans le questionnaire, mais loin des 120 € de LYNX. Nous demandons à l'école **environ 62 €** pour un premier prototype, port, TVA et imprévus compris. Une version sans batterie alimentée par NFC a été étudiée puis écartée pour l'instant.

Détail, hypothèses et sources : [audit-cout.md](audit-cout.md).

## Déclaration d'usage de l'IA

Claude (Anthropic, via Claude Code) a servi à structurer ce README, reformuler l'énoncé, convertir la matrice drawio en schéma Mermaid et rechercher les prix et licences des concurrents (sources citées sous le tableau). Le questionnaire, les schémas et les choix de positionnement sont ceux de l'équipe, qui a relu et validé l'ensemble.

## Contribution et regard critique

- [Gautier Fenaux](fenaux-gautier-contribution-critique.md)
- [Makhtar Diouf](diouf-makhtar-contribution-critique.md)
- [Hugo Soares](soares-hugo-contribution-critique.md)
- [Thibaut Resse](resse-thibaut-contribution-critique.md)
