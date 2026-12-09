# Contribution et regard critique : Thibaut Resse

## Ma contribution

Je me suis chargé du **[premier audit du coût matériel](audit-cout.md)**. Nous allons demander à l'école de financer le projet, et il manquait au jalon une réponse chiffrée à la question « combien coûte un Universal Token ? ». L'audit comprend :

- **Des choix techniques de départ** pour pouvoir chiffrer : écran e-paper 3,7 pouces, microcontrôleur ESP32-C3, batterie rechargeable, boîtier imprimé en 3D. Le jeton se pilote par des boutons et par une page web qu'il sert lui-même, donc sans application à installer.
- **Le coût d'un prototype**, environ 39 € de composants, à partir de prix relevés chez des revendeurs.
- **Une estimation du coût en série** sur 1 000 unités, soit environ 12 à 20 € de matériel par jeton, que j'ai comparée aux 5 à 20 € annoncés dans notre questionnaire.
- **Le budget à demander à l'école** : environ 780 € pour 5 prototypes puis 10 jetons sur notre propre circuit, ou environ 280 € pour une première phase seule.

## Regard critique

**Mes chiffres sont des prix catalogue, pas des devis.** Je n'ai contacté aucun fournisseur. Les prix en volume viennent de pages Alibaba ou de fabricants chinois, souvent optimistes et sans frais de port. Le transport des batteries lithium, le moule d'injection et la certification CE ne sont pas chiffrés, alors qu'ils peuvent coûter plusieurs milliers d'euros.

**Mes choix techniques n'ont pas été validés par l'équipe.** J'ai pris l'ESP32-C3 parce qu'il est courant et peu cher, mais un circuit Bluetooth seul (famille nRF52) consommerait moins et pourrait coûter moins cher. Je n'ai pas non plus testé le format 3,7 pouces sur une vraie table de jeu : il est un peu plus long qu'une carte sous protection.

**Le résultat contredit en partie notre questionnaire.** Même en série, un jeton complet ne descendra pas à 15 €. Le produit ne sera pas l'objet bon marché que les répondants imaginent, à moins de changer d'offre. Trois pistes existent : un jeton qui affiche plusieurs jetons à la fois, un kit à monter soi-même, ou un écran plus petit.

**Ce que j'en retiens.** Le prix est notre premier risque, comme l'avait relevé [Makhtar](diouf-makhtar-contribution-critique.md). Il faut maintenant le confronter à la réalité. Je demanderai un vrai devis à JLCPCB dès que le circuit sera dessiné. Je monterai un premier prototype pour mesurer la consommation et l'encombrement. Et nous demanderons en boutique ce que les joueurs paieraient en ayant l'objet sous les yeux.

## Usage de l'IA

J'ai utilisé Claude (Anthropic, via Claude Code) pour rechercher les prix des composants, monter les tableaux de l'audit et reformuler ces notes. J'ai relu l'ensemble et vérifié les calculs du budget.
