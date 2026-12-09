# Premier audit du coût matériel

> Objectif : savoir combien coûte un Universal Token, du prototype jusqu'à la série, et chiffrer la demande de financement à l'école pour un premier prototype.
> Prix relevés le 9 décembre 2026 chez des revendeurs en ligne (sources en bas de page). Les prix en dollars sont convertis au taux d'environ 0,9 € pour 1 $, puis arrondis à l'euro supérieur.

## En bref

- **Le jeton est une petite liseuse e-paper sans batterie.** Le joueur choisit la carte dans notre application, puis pose son téléphone sur le jeton. Le téléphone alimente l'écran par NFC et y envoie l'image, qui reste affichée sans consommer d'énergie.
- **Un prototype coûte environ 40 €**, avec un module e-paper NFC du commerce au format d'une carte.
- **En série (1 000 unités), le matériel coûterait environ 10 à 18 € par jeton**, soit un prix de vente de 25 à 50 €. C'est au-dessus des 5 à 20 € annoncés dans le questionnaire, mais bien en dessous des 120 € de LYNX.
- **Nous demandons à l'école environ 65 €** pour un premier prototype fonctionnel.

## 1. Fonctionnement et hypothèses techniques

1. Le joueur ouvre l'application Universal Token sur son téléphone et choisit un jeton (ou une carte) dans la base de données.
2. Il approche son téléphone du jeton. Le champ NFC du téléphone **alimente** l'électronique du jeton et lui **transmet** l'image.
3. L'écran e-paper se met à jour, puis garde l'image **sans aucune alimentation**, aussi longtemps que nécessaire.

| Fonction | Choix pour le prototype | Pourquoi |
|---|---|---|
| Écran et électronique | Module Waveshare 4,2 pouces « NFC-Powered e-Paper », boîtier compris | Il fonctionne sans batterie et sans soudure. Sa taille est proche de celle d'une carte. |
| Énergie | Aucune : le téléphone alimente le jeton pendant la mise à jour | Pas de batterie à acheter, à recharger, à transporter ou à recycler. |
| Choix du jeton | Application sur téléphone, NFC obligatoire (iPhone depuis iOS 13, la plupart des Android) | Le téléphone sert à la fois de source d'énergie, d'écran de sélection et de base de données. |
| Logiciel du prototype | Application officielle Waveshare (NFC E-Tag) pour les premiers tests, puis notre propre application | On valide le matériel avant d'écrire notre code. |

**Comparaison avec une version à batterie.** Un jeton avec batterie, puce Wi-Fi (ESP32) et boutons coûterait environ 39 € en prototype. Il permettrait de changer de jeton sans téléphone, mais demanderait une recharge régulière. La version NFC est plus simple, plus fine, et n'a aucune pièce d'usure.

**Lien avec le risque juridique** (soulevé par [Gautier](fenaux-gautier-contribution-critique.md)) : afficher le texte et les caractéristiques du jeton plutôt que l'illustration officielle évite d'utiliser les images de Wizards of the Coast.

## 2. Coût d'un prototype

| Composant | Prix | Source |
|---|---|---|
| Module Waveshare 4,2 pouces NFC-Powered e-Paper (boîtier compris) | ≈ 40 € | 38,97 à 39,99 $ chez Waveshare |
| Téléphone avec NFC | 0 € | Ceux de l'équipe |
| Application de test (NFC E-Tag, Waveshare) | 0 € | App Store et Android, gratuite |
| **Total** | **≈ 40 €** | |

**Option moins chère :** le module 2,9 pouces coûte 28,19 € chez OpenELAB (revendeur européen), mais il est deux fois plus petit qu'une carte.

## 3. Coût en série : peut-on atteindre 15 € ?

Le module Waveshare sert seulement à prototyper. En série, il faudrait concevoir notre propre circuit. STMicroelectronics publie justement un schéma de référence pour une étiquette e-paper sans batterie alimentée par NFC (note d'application AN5233, puce ST25DV).

Estimation pour 1 000 jetons :

| Poste | Coût par jeton | Base de l'estimation |
|---|---|---|
| Écran e-paper 2,9 à 4,2 pouces | 5 à 12 € | Dalles 2,9 pouces à 5,30–5,99 $ par 1 000 (Alibaba). Le 4,2 pouces est plus cher [à vérifier] |
| Puce NFC qui récupère l'énergie (ST25DV) | ≈ 1 € | [à vérifier sur LCSC] |
| Microcontrôleur basse consommation | ≈ 1 € | [à vérifier sur LCSC] |
| Condensateur de stockage et composants passifs | ≈ 0,50 € | Estimation |
| Circuit imprimé avec antenne gravée, et assemblage | 1 à 2 € | Les frais fixes de JLCPCB deviennent négligeables en volume |
| Boîtier injecté et emballage | ≈ 1,50 € | Hors moule, qui coûte plusieurs milliers d'euros [à vérifier] |
| **Coût matériel** | **≈ 10 à 18 €** | |

**Ce que ces chiffres ne comptent pas :** le moule d'injection, les tests de conformité CE (un jeton NFC passif est plus simple à certifier qu'un appareil Wi-Fi [à vérifier]), le montage, la marge des boutiques et la TVA. Le prix de vente vaut souvent 2,5 à 3 fois le coût matériel, **soit 25 à 50 € par jeton**.

**Ce que le NFC fait gagner** par rapport à la version à batterie : pas de batterie (1 à 4 €), pas de circuit de charge ni de prise USB, et des frais de transport moins élevés, puisque les batteries lithium voyagent en matière dangereuse.

## 4. Ce que ça change pour le projet

1. **Le prix déclaré (médiane 15 €) reste difficile à atteindre** pour un jeton complet, même en série. Comme le note [Hugo](soares-hugo-contribution-critique.md), un prix annoncé dans un questionnaire n'est pas forcément le prix payé. Il faut tester l'achat réel en boutique.
2. **L'application devient indispensable.** Un répondant rejette « une énième application », et notre README présente l'absence d'application obligatoire comme un avantage sur LYNX. Avec le NFC, chaque changement de jeton passe par le téléphone. Il faut soit assumer ce choix, soit rendre l'application très légère. Par exemple, une page web pourrait écrire sur le jeton via Web NFC dans Chrome sur Android (Web NFC ne fonctionne pas sur iPhone) [à vérifier].
3. **Le temps de mise à jour compte en pleine partie.** Le téléphone doit rester posé sur le jeton pendant le rafraîchissement : quelques secondes en noir et blanc, jusqu'à 16 secondes pour le modèle 4 couleurs. Le prototype doit mesurer si c'est acceptable à la table.
4. **Un jeton doit en remplacer plusieurs.** L'entretien avec Hugues demande qu'un jeton affiche plusieurs jetons à la fois, avec un compteur. Afficher « 5 × Soldat 1/1 » sur un seul jeton justifie un prix plus élevé que celui d'un jeton en carton.

## 5. Demande de financement à l'école : un prototype

Nous demandons de quoi construire **un seul prototype fonctionnel**, à présenter au jalon suivant. Il servira à vérifier le format à la table, le temps de mise à jour par NFC et la facilité d'usage, avant d'engager plus d'argent.

| Poste | Quantité | Coût |
|---|---|---|
| Module Waveshare 4,2 pouces NFC-Powered e-Paper | 1 | 40 € |
| Frais de port | | 15 € [à vérifier au moment de la commande] |
| **Sous-total** | | **55 €** |
| Imprévus : colis perdu, droits de douane si l'envoi vient de Chine | | 10 € |
| **Demande totale** | | **≈ 65 €** |

**Ce qui ne coûte rien :** les téléphones de l'équipe, l'application de test de Waveshare, et les outils pour développer notre application (Android Studio, Xcode). Pour tester sur iPhone, un compte Apple gratuit suffit. Il ne faudra payer le compte développeur Apple (99 $ par an) que pour publier l'application sur l'App Store.

**Et ensuite ?** Si le prototype est concluant, l'étape suivante serait de concevoir notre propre circuit NFC sur le modèle de ST (AN5233) et d'en fabriquer une petite série. Cette étape fera l'objet d'une demande séparée, chiffrée avec un vrai devis.

## 6. Limites de cet audit

- **Ce sont des prix catalogue relevés en ligne**, pas des devis. Les frais de port et les éventuels droits de douane dépendent du revendeur choisi.
- **Le chiffrage en série** repose sur des prix affichés par des fournisseurs, pas sur un devis négocié. Les prix de la puce NFC, du microcontrôleur et de l'écran 4,2 pouces en volume restent à vérifier. Les coûts du moule et de la certification ne sont pas chiffrés.
- **Le format 4,2 pouces** n'a pas encore été testé à la table de jeu.
- **La compatibilité des téléphones** n'est pas garantie : le wiki Waveshare signale que certains téléphones Samsung, Google et Sony ne fonctionnent pas avec le module 4,2 pouces.

## Sources

Relevés le 9 décembre 2026.

- Modules NFC sans batterie : [Waveshare, liste des e-paper 2,66 à 5 pouces](https://www.waveshare.com/product/displays/e-paper/epaper-2.htm) · [Waveshare 2,9 pouces NFC](https://www.waveshare.com/2.9inch-nfc-powered-e-paper.htm) · [OpenELAB, 2,9 pouces NFC](https://openelab.io/products/nfc-powered-e-paper) · [Wiki Waveshare 4,2 pouces NFC](https://www.waveshare.com/wiki/4.2inch_NFC-Powered_e-Paper) · [Manuel d'utilisation NFC-Powered e-Paper (PDF)](https://files.waveshare.com/upload/d/d7/NFC-Powered%20e-Paper.pdf)
- Application de test : [NFC E-Tag sur l'App Store](https://apps.apple.com/us/app/nfc-e-tag/id1518982217)
- Conception d'un circuit NFC sans batterie : [STMicroelectronics, note d'application AN5233 (PDF)](https://www.st.com/resource/en/application_note/dm00545186-energy-harvesting-with-st25dv-i2c-series-dynamic-nfc-tags-stmicroelectronics.pdf) · [ElectronicsForU, e-paper sans batterie](https://www.electronicsforu.com/electronics-projects/batteryless-e-paper-display)
- Écrans en volume : [Alibaba, dalles e-paper 2,9 pouces](https://www.alibaba.com/pla/EPD-Electronic-Price-Tag-ESL-E-paper_1600586887605.html) · [Orient Display](https://orientdisplay.com/products/2-9-e-paper-128x296-all-viewing-angle-spi-interface/)
- Circuit imprimé : [JLCPCB, assemblage de prototypes](https://jlcpcb.com/solutions/pcb-prototype-assembly)
- Version à batterie (comparaison) : [Good Display 3,7 pouces](https://buy-lcd.com/products/37-inch-416x240-e-paper-black-and-white-spi-fast-refresh-electronic-eink-display-screen-esl-gdey037t03) · [Seeed XIAO ESP32-C3](https://files.seeedstudio.com/Bazaar/product_pdf/113991054.pdf) · [Adafruit LiPo 500 mAh](https://www.adafruit.com/product/1578)

## Usage de l'IA

Claude (Anthropic, via Claude Code) a servi à rechercher les prix des composants, à monter les tableaux et à rédiger le texte. Le choix d'une liseuse NFC sans batterie vient de l'équipe. Les hypothèses techniques restent à valider avec elle.
