# Contribution et regard critique : Thibaut Resse

## Ma contribution

Je me suis chargé du **[premier audit du coût matériel](audit-cout.md)**. Nous allons demander à l'école de financer le projet, et il manquait au jalon une réponse chiffrée à la question « combien coûte un Universal Token ? ». L'audit compare deux versions d'une petite liseuse e-paper pilotée par notre application :

- **Sans batterie** : le téléphone, posé sur le jeton, l'alimente par NFC et y envoie l'image. Le prototype utilise un module Waveshare 4,2 pouces du commerce.
- **Avec batterie** : le téléphone envoie l'image à distance par Bluetooth. Le prototype assemble un écran 3,7 pouces, une carte ESP32-C3 et une batterie.

Pour chacune, j'ai chiffré :

- **Le budget du prototype** : environ 65 € sans batterie et 110 € avec batterie, port et imprévus compris.
- **Le coût matériel en série** sur 1 000 unités : environ 10 à 18 € sans batterie et 12 à 20 € avec, que j'ai comparé aux 5 à 20 € annoncés dans notre questionnaire.
- **La demande à l'école** : environ 175 € pour construire les deux prototypes et les comparer, ou 65 € pour la version sans batterie seule.

## Regard critique

**Mes chiffres sont des prix catalogue, pas des devis.** Je n'ai contacté aucun fournisseur. Les prix en volume viennent de pages Alibaba ou de fabricants chinois, souvent optimistes et sans frais de port. Le prix des puces en volume reste à vérifier, et le moule d'injection comme la certification CE ne sont pas chiffrés.

**L'application change notre argumentaire.** Les deux versions en ont besoin. Or notre README présente l'absence d'application obligatoire comme un avantage sur LYNX, et un répondant rejette « une énième application ». Notre différence devra se jouer ailleurs : multi-jeux, open source et prix.

**L'usage en partie n'est pas encore prouvé.** En NFC, le téléphone doit rester posé quelques secondes sur le jeton à chaque mise à jour. Avec batterie, je ne connais pas encore l'autonomie réelle : mon estimation vient de la fiche technique de la carte. Et aucun des deux formats d'écran n'a été testé sur une vraie table de jeu.

**Le prix reste un problème.** Même en série, un jeton complet ne descendra pas à 15 €. Le produit ne sera pas l'objet bon marché que les répondants imaginent, sauf si un jeton en remplace plusieurs, par exemple en affichant « 5 × Soldat 1/1 », comme le demandait Hugues en entretien.

**Ce que j'en retiens.** Le prix est notre premier risque, comme l'avait relevé [Makhtar](diouf-makhtar-contribution-critique.md). Construire les deux prototypes nous permettra de choisir à partir de faits : temps de mise à jour, autonomie, confort à la table. Nous demanderons aussi en boutique ce que les joueurs paieraient en ayant l'objet sous les yeux.

## Usage de l'IA

J'ai utilisé Claude (Anthropic, via Claude Code) pour rechercher les prix des composants, monter les tableaux de l'audit et reformuler ces notes. J'ai relu l'ensemble et vérifié les calculs du budget.
