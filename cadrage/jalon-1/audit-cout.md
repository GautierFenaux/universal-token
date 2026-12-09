# Premier audit du coût matériel

> Objectif : comparer le coût de deux versions du Universal Token, avec et sans batterie, du prototype jusqu'à la série, et chiffrer la demande de financement à l'école.
> Prix relevés le 9 décembre 2026 chez des revendeurs en ligne (sources en bas de page). Les prix en dollars sont convertis au taux d'environ 0,9 € pour 1 $, puis arrondis à l'euro supérieur.

## En bref

Le jeton est une petite liseuse e-paper. Dans les deux versions, le joueur choisit le jeton dans **l'application Universal Token** sur son téléphone, puis l'écran l'affiche et le garde sans consommer d'énergie.

| | Sans batterie (NFC) | Avec batterie (Bluetooth) |
|---|---|---|
| Comment l'image arrive | On pose le téléphone sur le jeton, qui est alimenté par le champ NFC | Le téléphone envoie l'image à distance |
| Prototype seul | ≈ 40 € | ≈ 39 € |
| **Budget prototype demandé** | **≈ 65 €** | **≈ 110 €** |
| Coût matériel en série (1 000 unités) | ≈ 10 à 18 € | ≈ 12 à 20 € |
| Prix de vente probable | 25 à 50 € | 30 à 60 € |

Les deux versions restent au-dessus des 5 à 20 € annoncés dans le questionnaire, mais bien en dessous des 120 € de LYNX.

## 1. Les deux versions

**Ce qui est commun : le parcours dans l'application.**

1. Le joueur importe une image ou en choisit une dans la bibliothèque de l'application.
2. Il règle les valeurs propres au jeu : force et endurance pour Magic, puissance pour Riftbound, quantité (« 5 × Soldat 1/1 »), état engagé, compteurs…
3. Il valide, et le jeton se met à jour.

L'image se choisit une fois, mais les valeurs changent souvent en cours de partie. Le plus rapide est donc de ne redessiner que la zone des valeurs (rafraîchissement partiel), en moins d'une seconde, plutôt que de renvoyer l'image entière. Elle affiche le texte et les caractéristiques du jeton plutôt que l'illustration officielle, ce qui évite d'utiliser les images de Wizards of the Coast (risque soulevé par [Gautier](fenaux-gautier-contribution-critique.md)).

| | Sans batterie (NFC) | Avec batterie (Bluetooth) |
|---|---|---|
| Matériel du prototype | Module Waveshare 4,2 pouces « NFC-Powered e-Paper », boîtier compris | Écran e-paper 3,7 pouces + carte ESP32-C3 (Bluetooth) + batterie 500 mAh + boîtier imprimé en 3D |
| Mise à jour complète | Téléphone posé sur le jeton : 4 s de rafraîchissement en 4,2 pouces noir et blanc, plus le transfert, soit environ 5 à 7 s [à mesurer]. Les modèles 4 couleurs montent à 16 s | À distance, sans poser le téléphone : environ 1,5 à 3 s [à mesurer] |
| Changer seulement une valeur | Impossible avec le module Waveshare, dont le logiciel est fermé et renvoie l'image entière. Possible plus tard avec notre propre circuit | Possible dès le prototype, puisque nous programmons la carte : moins d'une seconde |
| Plusieurs jetons | Un par un, en passant le téléphone sur chacun | Tous les jetons de la table depuis l'application |
| Recharge | Jamais | De temps en temps par USB-C. En veille, la carte ne consomme que 44 µA, donc l'autonomie devrait se compter en semaines ou en mois [à mesurer] |
| Montage | Aucun, le module est prêt à l'emploi | Soudure et assemblage par l'équipe |
| Téléphones compatibles | ⚠️ Selon Waveshare, ses modules NFC ne fonctionnent **pas avec les téléphones Samsung, Google et Sony**. Il faut vérifier les téléphones de l'équipe avant de commander. Notre propre circuit (puce ST25DV) lèverait sans doute cette limite [à vérifier] | Presque tous (Bluetooth Low Energy) |
| Points forts | Fin, léger, sans entretien, rien ne s'use | Plus pratique en partie, se met à jour sans manipulation |

## 2. Budget du prototype sans batterie (NFC)

| Poste | Quantité | Coût |
|---|---|---|
| Module Waveshare 4,2 pouces NFC-Powered e-Paper (boîtier compris) | 1 | 40 € |
| Frais de port | | 15 € [à vérifier au moment de la commande] |
| **Sous-total** | | **55 €** |
| Imprévus : colis perdu, droits de douane si l'envoi vient de Chine | | 10 € |
| **Total** | | **≈ 65 €** |

**Option moins chère :** le module 2,9 pouces coûte 28,19 € chez OpenELAB (revendeur européen), mais il est deux fois plus petit qu'une carte.

## 3. Budget du prototype avec batterie (Bluetooth)

| Poste | Quantité | Coût |
|---|---|---|
| Écran e-paper 3,7 pouces Good Display GDEY037T03 (1 + 1 de rechange, le verre nu est fragile) | 2 | 24 € |
| Adaptateur d'écran DESPI-C02 | 1 | 8 € |
| Carte Seeed XIAO ESP32-C3 (Bluetooth, gère la charge de la batterie) | 1 | 8 € |
| Batterie LiPo 500 mAh | 1 | 8 € |
| Interrupteur, fils, connecteurs | 1 lot | 8 € |
| Bobine de PLA de 1 kg pour le boîtier (0 € si le fablab de l'école fournit le filament) | 1 | 20 € |
| Frais de port (deux commandes chez des revendeurs européens) | | 20 € |
| **Sous-total** | | **96 €** |
| Imprévus (15 %) : casse, composant à racheter | | 14 € |
| **Total** | | **≈ 110 €** |

Le jeton lui-même coûte environ 39 € de pièces. Le reste correspond à l'écran de rechange, à la bobine de filament entière et aux frais de port, qui pèsent lourd sur une si petite commande.

## 4. Ce qui ne coûte rien dans les deux cas

- Les téléphones de l'équipe.
- Les outils pour développer l'application (Android Studio, Xcode) et pour programmer la carte (Arduino ou ESP-IDF).
- Les tests sur iPhone avec un compte Apple gratuit. Il ne faudra payer le compte développeur Apple (99 $ par an) que pour publier l'application sur l'App Store.
- Pour la version NFC, l'application de test de Waveshare (NFC E-Tag), qui permet de valider le matériel avant d'écrire notre code.

## 5. Coût en série : peut-on atteindre 15 € ?

Estimation pour 1 000 jetons, avec un circuit imprimé conçu par l'équipe. Pour la version NFC, STMicroelectronics publie un schéma de référence d'étiquette e-paper sans batterie (note d'application AN5233, puce ST25DV).

| Poste | Sans batterie (NFC) | Avec batterie (Bluetooth) |
|---|---|---|
| Écran e-paper 2,9 à 4,2 pouces | 5 à 12 € | 5 à 12 € |
| Électronique | ≈ 2 € (puce NFC ST25DV et microcontrôleur basse consommation [à vérifier]) | ≈ 2 € (module ESP32-C3 [à vérifier]) |
| Batterie et circuit de charge | — | 1 à 4 € |
| Composants passifs | ≈ 0,50 € | ≈ 0,50 € |
| Circuit imprimé et assemblage | 1 à 2 € | 2 à 3 € |
| Boîtier injecté et emballage | ≈ 1,50 € | ≈ 1,50 € |
| **Coût matériel** | **≈ 10 à 18 €** | **≈ 12 à 20 €** |

Pour l'écran, les dalles 2,9 pouces se vendent 5,30 à 5,99 $ par 1 000 (Alibaba). Le 4,2 pouces est plus cher [à vérifier].

**Ce que ces chiffres ne comptent pas :** le moule d'injection (plusieurs milliers d'euros [à vérifier]), les tests de conformité CE, le montage, la marge des boutiques et la TVA. Un appareil Bluetooth demande des tests radio, mais un module déjà certifié les réduit. Un jeton NFC passif est sans doute plus simple à certifier [à vérifier]. Le prix de vente vaut souvent 2,5 à 3 fois le coût matériel.

**Un repère :** une étiquette de prix électronique de supermarché en 2,9 pouces, avec pile, puce radio et boîtier, se vend 5,30 à 5,90 $ complète par 1 000. Le plancher industriel d'un petit appareil e-paper existe donc bien à ce niveau.

## 6. Ce que ça change pour le projet

1. **L'application est au cœur du produit.** Elle sert dans les deux versions. Il faudra donc revoir l'argument du README qui présente l'absence d'application comme un avantage sur LYNX, et convaincre les joueurs qui refusent « une énième application » (un répondant du questionnaire). Notre différence avec LYNX se jouera plutôt sur le multi-jeux, l'open source et le prix.
2. **Le prix déclaré (médiane 15 €) reste difficile à atteindre** pour un jeton complet, même en série. Comme le note [Hugo](soares-hugo-contribution-critique.md), un prix annoncé dans un questionnaire n'est pas forcément le prix payé. Il faut tester l'achat réel en boutique.
3. **Un jeton doit en remplacer plusieurs.** L'entretien avec Hugues demande qu'un jeton affiche plusieurs jetons à la fois, avec un compteur. Si un jeton à 30 € remplace une pile de jetons, de dés et de papier, la comparaison avec un jeton en carton n'est plus la bonne.
4. **Le choix entre les deux versions se fera à la table.** La version NFC est moins chère et sans entretien. La version Bluetooth est plus confortable en pleine partie. Seul un test avec des joueurs permettra de trancher.

## 7. Demande de financement à l'école

| Option | Ce qu'elle permet | Montant |
|---|---|---|
| A. Prototype sans batterie seul | Tester le principe du NFC et le format 4,2 pouces, sans soudure | ≈ 65 € |
| B. Prototype avec batterie seul | Tester la mise à jour à distance et mesurer l'autonomie | ≈ 110 € |
| **C. Les deux prototypes** | **Comparer les deux versions à la table avec des joueurs, puis choisir** | **≈ 175 €** |

L'option C est la plus utile pour décider, car elle compare les deux versions en conditions réelles. Si le budget est serré, l'option A reste la moins chère, et la plus rapide puisqu'il n'y a rien à souder.

## 8. Limites de cet audit

- **Ce sont des prix catalogue relevés en ligne**, pas des devis. Les frais de port et les éventuels droits de douane dépendent du revendeur choisi. Les batteries lithium voyagent en matière dangereuse, ce qui peut coûter plus cher.
- **Le chiffrage en série** repose sur des prix affichés par des fournisseurs, pas sur un devis négocié. Les prix des puces et de l'écran 4,2 pouces en volume restent à vérifier. Les coûts du moule et de la certification ne sont pas chiffrés.
- **Les formats 3,7 et 4,2 pouces** n'ont pas encore été testés à la table de jeu.
- **L'autonomie de la version à batterie** est une estimation à partir de la fiche technique de la carte. Elle doit être mesurée sur le prototype.

## Sources

Relevés le 9 décembre 2026.

- Modules NFC sans batterie : [Waveshare, liste des e-paper 2,66 à 5 pouces](https://www.waveshare.com/product/displays/e-paper/epaper-2.htm) · [Waveshare 2,9 pouces NFC](https://www.waveshare.com/2.9inch-nfc-powered-e-paper.htm) · [OpenELAB, 2,9 pouces NFC](https://openelab.io/products/nfc-powered-e-paper) · [Wiki Waveshare 4,2 pouces NFC](https://www.waveshare.com/wiki/4.2inch_NFC-Powered_e-Paper) · [Manuel d'utilisation NFC-Powered e-Paper (PDF)](https://files.waveshare.com/upload/d/d7/NFC-Powered%20e-Paper.pdf) · [Application NFC E-Tag](https://apps.apple.com/us/app/nfc-e-tag/id1518982217)
- Conception d'un circuit NFC sans batterie : [STMicroelectronics, note d'application AN5233 (PDF)](https://www.st.com/resource/en/application_note/dm00545186-energy-harvesting-with-st25dv-i2c-series-dynamic-nfc-tags-stmicroelectronics.pdf) · [ElectronicsForU, e-paper sans batterie](https://www.electronicsforu.com/electronics-projects/batteryless-e-paper-display)
- Version avec batterie : [Good Display 3,7 pouces (buy-lcd.com)](https://buy-lcd.com/products/37-inch-416x240-e-paper-black-and-white-spi-fast-refresh-electronic-eink-display-screen-esl-gdey037t03) · [Eckstein, 3,7 pouces](https://eckstein-shop.de/GooDisplay-37inch-E-Paper-E-ink-Display-416x240-GDEY037T03-EN) · [LaskaKit, adaptateur DESPI-C02](https://www.laskakit.cz/en/good-display-despi-c02-univerzalni-spi-e-paper-adapter/) · [Fiche technique Seeed XIAO ESP32-C3](https://files.seeedstudio.com/Bazaar/product_pdf/113991054.pdf) · [Eckstein, XIAO ESP32-C3](https://eckstein-shop.de/Seeed-Studio-XIAO-ESP32C3-Tiny-MCU-board-with-Wi-Fi-and-BLE-EN) · [Adafruit LiPo 500 mAh](https://www.adafruit.com/product/1578) · [LipolyBatteries, prix par quantité](https://lipolybatteries.com/product/3-7-500mah-lipo-ultra-thin-battery-lp701747)
- Écrans et étiquettes en volume : [Alibaba, dalles e-paper 2,9 pouces](https://www.alibaba.com/pla/EPD-Electronic-Price-Tag-ESL-E-paper_1600586887605.html) · [Orient Display](https://orientdisplay.com/products/2-9-e-paper-128x296-all-viewing-angle-spi-interface/) · [Made-in-China, étiquettes ESL 2,9 pouces](https://jhsmartcard.en.made-in-china.com/product/AFKfIaWcZetO/China-2-9-Inch-Electronic-Shelf-Label-E-Link-E-Paper-2-4GHz-ESL-Price-Tag-for-Retail-Store-Warehouse-Supermarket-.html)
- Circuit imprimé : [JLCPCB, assemblage de prototypes](https://jlcpcb.com/solutions/pcb-prototype-assembly)

## Usage de l'IA

Claude (Anthropic, via Claude Code) a servi à rechercher les prix des composants, à monter les tableaux et à rédiger le texte. Le principe du jeton (liseuse pilotée par une application, avec ou sans batterie) vient de l'équipe. Les hypothèses techniques restent à valider avec elle.
