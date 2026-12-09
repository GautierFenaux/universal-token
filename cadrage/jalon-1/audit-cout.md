# Premier audit du coût matériel

> Objectif : savoir combien coûte un Universal Token, du prototype jusqu'à la série, et chiffrer la demande de financement à l'école.
> Prix relevés le 9 décembre 2026 chez des revendeurs en ligne (sources en bas de page). Les prix en dollars sont convertis au taux d'environ 0,9 € pour 1 $, puis arrondis à l'euro supérieur.

## En bref

- **Un prototype coûte environ 40 € de composants**, ce qui confirme l'estimation de 40 à 60 € de nos [preuves terrain](preuves-terrain.md).
- **En série (1 000 unités), le matériel coûterait environ 12 à 20 € par jeton.** Le prix de vente serait alors de 30 à 60 €, au-dessus des 5 à 20 € annoncés dans le questionnaire, mais bien en dessous des 120 € de LYNX.
- **Nous demandons à l'école environ 780 €** pour fabriquer 5 prototypes, puis 10 jetons sur un circuit imprimé conçu par nous.

## 1. Hypothèses techniques

Ces choix servent à chiffrer le projet. Ils pourront évoluer au jalon suivant.

| Fonction | Choix pour le prototype | Pourquoi |
|---|---|---|
| Écran | E-paper 3,7 pouces noir et blanc, 416 × 240 pixels (Good Display GDEY037T03) | Le plus proche du format d'une carte. L'image reste affichée sans consommer d'énergie. |
| Cerveau | Carte Seeed XIAO ESP32-C3 (Wi-Fi + Bluetooth) | Coûte environ 5 $, gère déjà la charge de la batterie et consomme 44 µA en veille. |
| Liaison avec l'écran | Carte adaptatrice DESPI-C02 | Elle évite de souder un circuit de pilotage pour le prototype. |
| Énergie | Batterie LiPo 3,7 V de 500 mAh, rechargeable par USB-C | L'écran ne consomme qu'au changement d'image, donc l'autonomie ne pose pas de problème. |
| Choix du jeton | Boutons sur le jeton et **page web servie par le jeton lui-même** | Il n'y a aucune application à installer. C'est la critique remontée par le questionnaire et le défaut de LYNX. |
| Boîtier | Impression 3D en PLA | C'est le moins cher en petite quantité, et il se modifie facilement. |

**Point à vérifier :** l'écran 3,7 pouces mesure 93 × 53 mm, soit un peu plus long qu'une carte sous protection (environ 66 × 91 mm). Une maquette nous dira si c'est gênant, sinon nous passerons à un écran 2,9 pouces (79 × 36 mm).

**Lien avec le risque juridique** (soulevé par [Gautier](fenaux-gautier-contribution-critique.md)) : afficher le texte et les caractéristiques du jeton plutôt que l'illustration officielle évite d'utiliser les images de Wizards of the Coast. Ça allège aussi la mémoire nécessaire : une image 1 bit en 416 × 240 pèse environ 12,5 Ko.

## 2. Coût d'un prototype (composants du commerce, à l'unité)

| Composant | Prix unitaire | Source |
|---|---|---|
| Écran e-paper 3,7 pouces GDEY037T03 | 12 € | 9,25 $ chez Good Display, 13,95 € TTC chez Eckstein (Allemagne) |
| Adaptateur DESPI-C02 | 8 € | 7,35 € chez LaskaKit (UE) |
| Seeed XIAO ESP32-C3 | 8 € | 4,90 $ chez Seeed, 7,95 € TTC chez Eckstein |
| Batterie LiPo 500 mAh | 8 € | 7,95 $ chez Adafruit |
| Boutons, interrupteur, fils | 2 € | Estimation |
| Boîtier imprimé en 3D (environ 30 g de PLA) | 1 € | Bobine de 1 kg à environ 20 € |
| **Total** | **≈ 39 €** | |

Les prix retenus sont ceux des revendeurs européens. Ils sont plus chers qu'en Chine mais évitent les frais de douane et les délais.

## 3. Coût en série : peut-on atteindre 15 € ?

Estimation pour 1 000 jetons, avec un circuit imprimé conçu par l'équipe qui regroupe le microcontrôleur, le pilotage de l'écran et la charge.

| Poste | Coût par jeton | Base de l'estimation |
|---|---|---|
| Écran e-paper 2,9 à 3,7 pouces | 5 à 9 € | Dalles 2,9 pouces à 5,30–5,99 $ par 1 000 (Alibaba) |
| Microcontrôleur (module ESP32-C3) | ≈ 2 € | [à vérifier sur LCSC] |
| Circuit imprimé et assemblage | 2 à 3 € | Les frais fixes de JLCPCB deviennent négligeables en volume |
| Composants passifs, boutons | ≈ 1 € | Estimation |
| Batterie | 1 à 4 € | 3,90 à 6 $ par 100, moins de 1 $ en commande d'usine |
| Boîtier injecté et emballage | ≈ 1,50 € | Hors moule, qui coûte plusieurs milliers d'euros [à vérifier] |
| **Coût matériel** | **≈ 12 à 20 €** | |

**Ce que ces chiffres ne comptent pas :** le moule d'injection, la **certification CE** obligatoire pour un appareil radio (un module déjà certifié réduit les tests sans les supprimer), le montage, la marge des boutiques et la TVA. En pratique, le prix de vente vaut souvent 2,5 à 3 fois le coût matériel, **soit 30 à 60 € par jeton**.

**Un repère qui montre que c'est faisable :** une étiquette de prix électronique de supermarché en 2,9 pouces se vend **5,30 à 5,90 $ complète** par 1 000 (écran, puce radio, pile et boîtier). Le plancher industriel d'un petit appareil e-paper existe donc bien à ce niveau. Le projet libre OpenEPaperLink reprogramme ces étiquettes, mais sa licence (CC BY-NC-SA 4.0) **interdit l'usage commercial**. C'est utile pour nos tests, pas pour un produit vendu.

## 4. Ce que ça change pour le projet

1. **Le prix déclaré (médiane 15 €) n'est pas atteignable pour un jeton complet**, même en série. Comme le note [Hugo](soares-hugo-contribution-critique.md), un prix annoncé dans un questionnaire n'est pas forcément le prix payé. Il faut tester l'achat réel en boutique.
2. **Un jeton doit en remplacer plusieurs.** L'entretien avec Hugues demande qu'un jeton affiche plusieurs jetons à la fois, avec un compteur. Si un appareil à 40 € remplace une pile de jetons, de dés et de papier, la comparaison avec un jeton à 15 € n'est plus la bonne.
3. **Le kit open source à monter soi-même** (environ 40 € de pièces, voir la partie 2) donne une offre moins chère que LYNX dès maintenant, sans attendre la série.
4. **On peut réduire le coût :**
   - un écran plus petit (2,13 ou 2,9 pouces) ;
   - une batterie de 100 à 200 mAh, puisque la veille ne consomme que 44 µA ;
   - un circuit Bluetooth seul (famille nRF52) à la place du Wi-Fi, qui pourrait tenir sur une pile bouton.

## 5. Demande de financement à l'école

### Phase 1 : 5 prototypes en composants du commerce

| Poste | Quantité | Coût |
|---|---|---|
| Écrans 3,7 pouces (dont 1 de rechange, le verre est fragile) | 6 | 72 € |
| Adaptateurs DESPI-C02 | 5 | 37 € |
| Seeed XIAO ESP32-C3 | 5 | 40 € |
| Batteries LiPo 500 mAh | 5 | 40 € |
| Lot de boutons, interrupteurs, fils, connecteurs | 1 | 15 € |
| Bobine de PLA de 1 kg | 1 | 20 € |
| Frais de port | | 20 € |
| **Sous-total phase 1** | | **244 €** |

### Phase 2 : 10 jetons sur notre propre circuit imprimé

| Poste | Quantité | Coût |
|---|---|---|
| Fabrication et assemblage des circuits (JLCPCB) | 10 | ≈ 200 € (fourchette 100 à 350 €) |
| Écrans 3,7 pouces | 10 | 100 € |
| Batteries LiPo | 10 | 70 € |
| Port, TVA à l'import et douane | | 60 € |
| **Sous-total phase 2** | | **430 €** |

La conception du circuit (KiCad) et le firmware ne coûtent rien d'autre que le temps de l'équipe.

### Total

| | Montant |
|---|---|
| Phase 1 + phase 2 | 674 € |
| Imprévus (15 %) : casse, composant épuisé, deuxième version du circuit | 101 € |
| **Demande totale** | **≈ 780 €** |

**Si l'école préfère commencer petit :** la phase 1 seule, avec 15 % d'imprévus, coûte **environ 280 €**. Elle suffit pour présenter un prototype fonctionnel au jalon suivant et décider ensuite de la phase 2.

## 6. Limites de cet audit

- **Ce sont des prix catalogue relevés en ligne**, pas des devis. Les prix chinois n'incluent pas toujours le port, et les batteries lithium voyagent en matière dangereuse, ce qui coûte plus cher.
- **Le chiffrage en série** repose sur des prix affichés par des fournisseurs, pas sur un devis négocié. Les coûts du moule et de la certification CE ne sont pas chiffrés.
- **Le coût du circuit de la phase 2** dépend du schéma, qui n'est pas encore dessiné. Le devis en ligne de JLCPCB donnera le prix exact dès que le circuit existera.
- **Le format 3,7 pouces** n'a pas encore été testé à la table de jeu.

## Sources

Relevés le 9 décembre 2026.

- Écran 3,7 pouces : [Good Display (buy-lcd.com)](https://buy-lcd.com/products/37-inch-416x240-e-paper-black-and-white-spi-fast-refresh-electronic-eink-display-screen-esl-gdey037t03) · [Eckstein](https://eckstein-shop.de/GooDisplay-37inch-E-Paper-E-ink-Display-416x240-GDEY037T03-EN)
- Écran 2,9 pouces : [Waveshare, dalle nue](https://www.waveshare.com/2.9inch-e-paper.htm) · [LCSC](https://www.lcsc.com/product-detail/e-Ink-Screen_Waveshare-2-9inch-e-Paper-Module_C359943.html) · [Orient Display](https://orientdisplay.com/products/2-9-e-paper-128x296-all-viewing-angle-spi-interface/)
- Adaptateur DESPI-C02 : [LaskaKit](https://www.laskakit.cz/en/good-display-despi-c02-univerzalni-spi-e-paper-adapter/)
- Microcontrôleur : [Fiche technique Seeed XIAO ESP32-C3](https://files.seeedstudio.com/Bazaar/product_pdf/113991054.pdf) · [Eckstein](https://eckstein-shop.de/Seeed-Studio-XIAO-ESP32C3-Tiny-MCU-board-with-Wi-Fi-and-BLE-EN)
- Batterie : [Adafruit LiPo 500 mAh](https://www.adafruit.com/product/1578) · [LipolyBatteries, prix par quantité](https://lipolybatteries.com/product/3-7-500mah-lipo-ultra-thin-battery-lp701747)
- Circuit imprimé : [JLCPCB, assemblage de prototypes](https://jlcpcb.com/solutions/pcb-prototype-assembly) · [JLCPCB, devis réels](https://jlcpcb.com/blog/reduce-pcb-assembly-cost-prototype)
- Étiquettes électroniques en volume : [Made-in-China, ESL 2,9 pouces](https://jhsmartcard.en.made-in-china.com/product/AFKfIaWcZetO/China-2-9-Inch-Electronic-Shelf-Label-E-Link-E-Paper-2-4GHz-ESL-Price-Tag-for-Retail-Store-Warehouse-Supermarket-.html) · [Alibaba, dalles e-paper](https://www.alibaba.com/pla/EPD-Electronic-Price-Tag-ESL-E-paper_1600586887605.html)
- OpenEPaperLink : [dépôt GitHub (licence CC BY-NC-SA 4.0)](https://github.com/OpenEPaperLink/OpenEPaperLink)

## Usage de l'IA

Claude (Anthropic, via Claude Code) a servi à rechercher les prix des composants, à monter les tableaux et à rédiger le texte. Les hypothèses techniques et les quantités demandées sont à valider par l'équipe.
