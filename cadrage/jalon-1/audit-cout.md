# Premier audit du coût matériel

> Objectif : savoir combien coûte un Universal Token, du prototype jusqu'à la série, et chiffrer la demande de financement à l'école pour un premier prototype.
> Prix relevés le 9 décembre 2026 chez des revendeurs en ligne (sources en bas de page). Les prix en dollars sont convertis au taux d'environ 0,9 € pour 1 $, puis arrondis à l'euro supérieur.

## En bref

- **Le jeton est une petite liseuse e-paper avec batterie, pilotée en Bluetooth par notre application.** Le joueur choisit le jeton et ses valeurs sur son téléphone, et l'image arrive à distance, sans poser le téléphone. L'écran garde l'image sans consommer d'énergie.
- **Un prototype coûte environ 30 à 41 €** selon la taille de l'écran, grâce à une carte tout-en-un (Seeed XIAO ePaper EN05) qui évite l'adaptateur et la soudure.
- **Nous demandons à l'école environ 60 €**, port, TVA et imprévus compris, contre 110 € dans la première version de cet audit.
- **En série (1 000 unités), le matériel coûterait environ 12 à 22 € par jeton**, soit un prix de vente de 30 à 60 €. C'est au-dessus des 5 à 20 € annoncés dans le questionnaire, mais bien en dessous des 120 € de LYNX.

## 1. Fonctionnement

**Le parcours dans l'application :**

1. Le joueur importe une image ou en choisit une dans la bibliothèque de l'application.
2. Il règle les caractéristiques propres au jeu : force et endurance pour Magic, puissance pour Riftbound, niveau (étoiles), ATK et DEF pour Yu-Gi-Oh!, ainsi que les effets appliqués à la carte. Si le joueur a plusieurs exemplaires identiques, le jeton peut afficher une quantité (« × 4 »).
3. Il valide, et l'application envoie la mise à jour au jeton en Bluetooth. (ou en nfc selon la décision finale)

L'image se choisit une fois, mais les valeurs changent souvent en cours de partie. Le jeton ne redessine donc que la zone des valeurs (rafraîchissement partiel), en moins d'une seconde, au lieu de recevoir l'image entière à chaque fois. C'est possible parce que nous programmons nous-mêmes la carte.

| Fonction | Choix pour le prototype | Pourquoi |
|---|---|---|
| Carte électronique | Seeed XIAO ePaper Display Board EN05 | Puce Bluetooth basse consommation nRF52840, prise pour l'écran, prise batterie, interrupteur et 3 boutons sur une seule carte à 9,90 $. Pas d'adaptateur, pas de soudure. |
| Écran | E-paper noir et blanc 4,2 pouces, 400 × 300 pixels (option moins chère : 2,9 pouces) | Le 4,2 pouces a une surface d'affichage de 85 × 64 mm, proche de celle d'une carte. |
| Énergie | Batterie LiPo rechargeable par USB-C | L'écran ne consomme qu'au changement d'image, et la puce Bluetooth très peu en veille. L'autonomie devrait se compter en semaines [à mesurer]. |
| Liaison | Bluetooth Low Energy | Compatible avec presque tous les téléphones, iPhone et Android, sans les restrictions du NFC. |
| Boîtier | Impression 3D en PLA au fablab de l'école | Le moins cher en petite quantité, et facile à modifier. |

**Lien avec le risque juridique** (soulevé par [Gautier](fenaux-gautier-contribution-critique.md)) : l'application affiche par défaut le texte et les caractéristiques du jeton plutôt que l'illustration officielle, ce qui évite de distribuer les images de Wizards of the Coast. Si le joueur importe une image, c'est son choix.

## 2. Coût d'un prototype

| Composant | Écran 4,2 pouces (recommandé) | Écran 2,9 pouces (économique) | Source |
|---|---|---|---|
| Carte XIAO ePaper EN05 (nRF52840) | 9 € | 9 € | 9,90 $ chez Seeed |
| Écran e-paper noir et blanc | 18 € | 9 € | 19,95 $ (4,2 pouces) ou 9,95 $ (2,9 pouces) chez Seeed |
| TVA à l'import (20 %) | 6 € | 4 € | Commande hors UE |
| Batterie LiPo 500 mAh, prise JST 2 mm | 8 € | 8 € | 7,95 $ chez Adafruit |
| Boîtier imprimé en 3D | 0 € | 0 € | Fablab de l'école [à confirmer] |
| **Prix du jeton** | **≈ 41 €** | **≈ 30 €** | |

**Pourquoi c'est moins cher que la première version de cet audit (110 €) :**
- La carte tout-en-un remplace la carte ESP32 et l'adaptateur d'écran (16 €).
- On ne prend plus d'écran de rechange (12 €) : la prise de l'écran est sur la carte, donc le verre est moins exposé pendant le montage.
- Le boîtier est imprimé au fablab au lieu d'acheter une bobine entière (20 €).
- Tout est commandé en une seule fois, donc un seul envoi à payer.

## 3. Demande de financement à l'école

| Poste | Écran 4,2 pouces | Écran 2,9 pouces |
|---|---|---|
| Jeton (partie 2) | 41 € | 30 € |
| Frais de port | 15 € [à vérifier à la commande] | 15 € |
| Imprévus (10 %) | 6 € | 5 € |
| **Demande totale** | **≈ 62 €** | **≈ 50 €** |

Nous recommandons le **4,2 pouces**, parce qu'un jeton de la taille d'une carte est plus lisible à la table. Le 2,9 pouces économise une dizaine d'euros, mais son écran est deux fois plus petit.

**Ce qui ne coûte rien :** les téléphones de l'équipe, les outils pour développer l'application (Android Studio, Xcode) et pour programmer la carte (Arduino, PlatformIO). Les tests sur iPhone se font avec un compte Apple gratuit. Le compte développeur Apple (99 $ par an) ne sera nécessaire que pour publier l'application sur l'App Store.

**Pour réduire encore :** si l'école passe la commande avec celle d'autres projets, ou chez un fournisseur habituel, les frais de port disparaissent et la demande tombe à environ 45 €.

## 4. Coût en série : peut-on atteindre 15 € ?

Estimation pour 1 000 jetons, avec un circuit imprimé conçu par l'équipe à partir de la carte du prototype.

| Poste | Écran 2,9 pouces | Écran 4,2 pouces | Base de l'estimation |
|---|---|---|---|
| Écran e-paper | 5 à 6 € | 8 à 12 € | 5,30 à 5,99 $ par 1 000 en 2,9 pouces (Alibaba). Le 4,2 pouces est plus cher [à vérifier] |
| Puce Bluetooth (famille nRF52) | 2 à 3 € | 2 à 3 € | [à vérifier sur LCSC] |
| Batterie 150 à 300 mAh | 1 à 2 € | 1 à 2 € | 3,90 à 6 $ par 100, moins de 1 $ en commande d'usine |
| Circuit imprimé, composants passifs et assemblage | 2,50 à 3,50 € | 2,50 à 3,50 € | Les frais fixes de JLCPCB deviennent négligeables en volume |
| Boîtier injecté et emballage | ≈ 1,50 € | ≈ 1,50 € | Hors moule, qui coûte plusieurs milliers d'euros [à vérifier] |
| **Coût matériel** | **≈ 12 à 16 €** | **≈ 15 à 22 €** | |

**Ce que ces chiffres ne comptent pas :** le moule d'injection, les tests de conformité CE (un module Bluetooth déjà certifié les réduit sans les supprimer), le montage, la marge des boutiques et la TVA. Le prix de vente vaut souvent 2,5 à 3 fois le coût matériel, **soit environ 30 à 50 € en 2,9 pouces et 40 à 60 € en 4,2 pouces**.

**Un repère :** une étiquette de prix électronique de supermarché en 2,9 pouces, avec pile, puce radio et boîtier, se vend 5,30 à 5,90 $ complète par 1 000. Le plancher industriel d'un petit appareil e-paper existe donc bien à ce niveau.

## 5. Ce que ça change pour le projet

1. **L'application est au cœur du produit.** Il faudra revoir l'argument du README qui présente l'absence d'application comme un avantage sur LYNX, et convaincre les joueurs qui refusent « une énième application » (un répondant du questionnaire). Notre différence avec LYNX se jouera plutôt sur le multi-jeux, l'open source et le prix.
2. **Le prix déclaré (médiane 15 €) reste difficile à atteindre** pour un jeton complet, même en série. Comme le note [Hugo](soares-hugo-contribution-critique.md), un prix annoncé dans un questionnaire n'est pas forcément le prix payé. Il faut tester l'achat réel en boutique.
3. **Un jeton représente une carte.** Il ne remplace pas une pile de jetons différents, mais il affiche toujours l'état à jour de sa carte (caractéristiques, effets, quantité « × 4 »), là où les joueurs empilent aujourd'hui un jeton, des dés et des notes. Sa valeur se joue donc sur la lisibilité, qu'Elise juge décisive en entretien, plus que sur le nombre de jetons remplacés.
4. **Un kit à monter soi-même** (carte, écran, batterie et fichier du boîtier, environ 30 à 40 €) permet de proposer une offre dès maintenant, sans attendre la série.

## 6. Piste écartée : un jeton sans batterie alimenté par NFC

Nous avons étudié une version sans batterie : le téléphone, posé sur le jeton, l'alimente par NFC et lui envoie l'image. Le module Waveshare 4,2 pouces existe pour environ 40 €, et un prototype aurait coûté environ 65 €. Nous l'écartons pour l'instant :
- **Le module est fermé** : impossible de ne mettre à jour que les valeurs. Chaque changement renvoie l'image entière, soit environ 5 à 7 secondes téléphone posé sur le jeton (16 secondes pour les modèles couleur).
- **Il ne fonctionne pas avec les téléphones Samsung, Google et Sony**, selon Waveshare.
- **Concevoir notre propre circuit NFC** (récupération d'énergie, puce ST25DV) est nettement plus complexe qu'un circuit Bluetooth.

La piste reste intéressante pour la suite : pas de batterie, pas de recharge, un jeton plus fin.

## 7. Limites de cet audit

- **Ce sont des prix catalogue relevés en ligne**, pas des devis. Les frais de port et la TVA à l'import dépendent du revendeur. Les batteries lithium voyagent en matière dangereuse, ce qui peut coûter plus cher.
- **Le chiffrage en série** repose sur des prix affichés par des fournisseurs, pas sur un devis négocié. Les prix de la puce Bluetooth et de l'écran 4,2 pouces en volume restent à vérifier. Les coûts du moule et de la certification ne sont pas chiffrés.
- **La compatibilité entre la carte EN05 et l'écran 4,2 pouces de Seeed** est annoncée par Seeed, mais elle n'a pas été testée par l'équipe. Le connecteur de la batterie doit aussi correspondre (JST 2 mm), **polarité comprise** : elle varie selon les fabricants, et une batterie branchée à l'envers peut détruire la carte.
- **L'autonomie** est une estimation. Elle doit être mesurée sur le prototype.
- **Le format 4,2 pouces** n'a pas encore été testé à la table de jeu.

## Sources

Relevés le 9 décembre 2026.

- Carte et écrans : [Seeed Studio, rayon écrans et cartes e-paper](https://www.seeedstudio.com/HMI-Display-c-2244.html) · [OpenELAB, XIAO ePaper EN05 (revendeur européen)](https://openelab.io/products/seeed-studio-xiao-epaper-display-board-en05-nrf52840-plus) · [DigiKey, XIAO ePaper EN05](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/100003489/28959917)
- Batterie : [Adafruit LiPo 500 mAh](https://www.adafruit.com/product/1578) · [LipolyBatteries, prix par quantité](https://lipolybatteries.com/product/3-7-500mah-lipo-ultra-thin-battery-lp701747)
- Écrans et étiquettes en volume : [Alibaba, dalles e-paper 2,9 pouces](https://www.alibaba.com/pla/EPD-Electronic-Price-Tag-ESL-E-paper_1600586887605.html) · [Orient Display](https://orientdisplay.com/products/2-9-e-paper-128x296-all-viewing-angle-spi-interface/) · [Made-in-China, étiquettes ESL 2,9 pouces](https://jhsmartcard.en.made-in-china.com/product/AFKfIaWcZetO/China-2-9-Inch-Electronic-Shelf-Label-E-Link-E-Paper-2-4GHz-ESL-Price-Tag-for-Retail-Store-Warehouse-Supermarket-.html)
- Circuit imprimé : [JLCPCB, assemblage de prototypes](https://jlcpcb.com/solutions/pcb-prototype-assembly)
- Piste NFC écartée : [Waveshare 2,9 pouces NFC (temps de rafraîchissement par modèle)](https://www.waveshare.com/2.9inch-nfc-powered-e-paper.htm) · [Wiki Waveshare 4,2 pouces NFC (téléphones compatibles)](https://www.waveshare.com/wiki/4.2inch_NFC-Powered_e-Paper) · [STMicroelectronics, note d'application AN5233 (PDF)](https://www.st.com/resource/en/application_note/dm00545186-energy-harvesting-with-st25dv-i2c-series-dynamic-nfc-tags-stmicroelectronics.pdf)

## Usage de l'IA

Claude (Anthropic, via Claude Code) a servi à rechercher les prix des composants, à monter les tableaux et à rédiger le texte. Le principe du jeton (liseuse pilotée par une application en Bluetooth, avec batterie) vient de l'équipe, qui a écarté la version NFC. Les hypothèses techniques restent à valider avec elle.
