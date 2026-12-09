# Contribution et regard critique : Thibaut Resse

## Ma contribution

Je me suis chargé du **[premier audit du coût matériel](audit-cout.md)**. Nous allons demander à l'école de financer le projet, et il manquait au jalon une réponse chiffrée à la question « combien coûte un Universal Token ? ». L'audit comprend :

- **Le principe technique chiffré** : une petite liseuse e-paper sans batterie. Le téléphone, posé sur le jeton, l'alimente par NFC et y envoie l'image choisie dans l'application.
- **Le coût d'un prototype**, environ 40 € avec un module Waveshare 4,2 pouces du commerce, comparé à une version à batterie et Wi-Fi (environ 39 €).
- **Une estimation du coût en série** sur 1 000 unités, soit environ 10 à 18 € de matériel par jeton, que j'ai comparée aux 5 à 20 € annoncés dans notre questionnaire.
- **Le budget à demander à l'école** : environ 65 € pour un premier prototype fonctionnel, port et imprévus compris.

## Regard critique

**Mes chiffres sont des prix catalogue, pas des devis.** Je n'ai contacté aucun fournisseur. Les prix en volume viennent de pages Alibaba ou de fabricants chinois, souvent optimistes et sans frais de port. Le prix de la puce NFC et du microcontrôleur en volume reste à vérifier, et le moule d'injection comme la certification CE ne sont pas chiffrés.

**Le NFC contredit un de nos arguments.** Notre README présente l'absence d'application obligatoire comme un avantage sur LYNX, et un répondant rejette « une énième application ». Or, avec le NFC, chaque changement de jeton passe par le téléphone. Il faudra soit assumer ce choix face aux joueurs, soit rendre l'application la plus légère possible, par exemple une page web plutôt qu'une application à installer.

**L'usage en partie n'est pas encore prouvé.** Le téléphone doit rester posé sur le jeton pendant plusieurs secondes à chaque mise à jour. Je ne sais pas encore si c'est acceptable en pleine partie, ni si le format 4,2 pouces trouve sa place sur la table. Certains téléphones ne sont pas non plus compatibles avec le module.

**Le prix reste un problème.** Même en série et sans batterie, un jeton complet ne descendra pas à 15 €. Le produit ne sera pas l'objet bon marché que les répondants imaginent, sauf si un jeton en remplace plusieurs, par exemple en affichant « 5 × Soldat 1/1 », comme le demandait Hugues en entretien.

**Ce que j'en retiens.** Le prix est notre premier risque, comme l'avait relevé [Makhtar](diouf-makhtar-contribution-critique.md). Le prototype doit répondre à trois questions : combien de temps prend une mise à jour, le format est-il pratique à la table, et les joueurs acceptent-ils de sortir leur téléphone. Nous demanderons aussi en boutique ce que les joueurs paieraient en ayant l'objet sous les yeux.

## Usage de l'IA

J'ai utilisé Claude (Anthropic, via Claude Code) pour rechercher les prix des composants, monter les tableaux de l'audit et reformuler ces notes. J'ai relu l'ensemble et vérifié les calculs du budget.
