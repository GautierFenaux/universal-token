# Contribution et regard critique : Thibaut Resse

## Ma contribution

Je me suis chargé du **[premier audit du coût matériel](audit-cout.md)**. Nous allons demander à l'école de financer le projet, et il manquait au jalon une réponse chiffrée à la question « combien coûte un Universal Token ? ». L'audit porte sur une petite liseuse e-paper avec batterie, pilotée en Bluetooth par notre application. Il comprend :

- **Le parcours dans l'application** et les choix techniques du prototype, autour d'une carte tout-en-un (Seeed XIAO ePaper EN05, puce Bluetooth nRF52840) qui évite l'adaptateur et la soudure.
- **Le coût d'un prototype** : environ 41 € avec un écran 4,2 pouces, ou 30 € en 2,9 pouces.
- **Une estimation du coût en série** sur 1 000 unités, soit environ 12 à 22 € de matériel par jeton, que j'ai comparée aux 5 à 20 € annoncés dans notre questionnaire.
- **La demande à l'école** : environ 62 €, port, TVA et imprévus compris.
- **L'étude d'une version sans batterie alimentée par NFC**, écartée pour l'instant : module fermé, mise à jour lente et téléphones Samsung, Google et Sony incompatibles.

## Regard critique

**Ma première version était trop chère.** J'avais d'abord chiffré le prototype à 110 €, avec un écran de rechange, une bobine de filament entière et deux cartes séparées. En cherchant une carte tout-en-un et en passant par le fablab, la demande est tombée à environ 62 €. J'aurais dû comparer les cartes existantes avant de composer mon propre montage.

**Mes chiffres sont des prix catalogue, pas des devis.** Je n'ai contacté aucun fournisseur. Les prix en volume viennent de pages Alibaba ou de fabricants chinois, souvent optimistes et sans frais de port. Le prix de la puce Bluetooth en volume reste à vérifier, et le moule d'injection comme la certification CE ne sont pas chiffrés.

**L'application change notre argumentaire.** Notre README présente l'absence d'application obligatoire comme un avantage sur LYNX, et un répondant rejette « une énième application ». Notre différence devra se jouer ailleurs : multi-jeux, open source et prix.

**L'usage en partie n'est pas encore prouvé.** Je ne connais pas encore l'autonomie réelle : mon estimation vient des fiches techniques. Le format 4,2 pouces n'a pas été testé sur une vraie table de jeu.

**Le prix reste un problème.** Même en série, un jeton complet ne descendra pas à 15 €. Le produit ne sera pas l'objet bon marché que les répondants imaginent, sauf si un jeton en remplace plusieurs, par exemple en affichant « 5 × Soldat 1/1 », comme le demandait Hugues en entretien.

**Ce que j'en retiens.** Le prix est notre premier risque, comme l'avait relevé [Makhtar](diouf-makhtar-contribution-critique.md). Le prototype doit mesurer l'autonomie, la vitesse de mise à jour des valeurs et le confort à la table. Nous demanderons aussi en boutique ce que les joueurs paieraient en ayant l'objet sous les yeux.

## Usage de l'IA

J'ai utilisé Claude (Anthropic, via Claude Code) pour rechercher les prix des composants, monter les tableaux de l'audit et reformuler ces notes. J'ai relu l'ensemble et vérifié les calculs du budget.
