# Git Legends

Chaque membre de votre équipe devient une carte à collectionner : un rôle, un pouvoir spécial, des statistiques et une rareté (Commune, Rare, Épique ou Légendaire). Les cartes sont générées à partir de vos noms, sans API externe : un même nom donne toujours la même carte.

Votre mission : mettre ce site en ligne en équipe, avec Git et un déploiement entièrement automatisé, puis l'enrichir.

Le code du site et le pipeline de déploiement sont fournis. Le reste est à vous.

## Partie 1 : créer et partager le dépôt

### Créer le dépôt distant

- Créez sur GitHub un dépôt nommé `git-legends`.
- Il doit être **public**. Un dépôt privé m'est inaccessible : il sera noté 0/20.
- Il doit être créé entièrement vide : pas de README, pas de `.gitignore`, pas de licence.
- Tous les membres de l'équipe doivent pouvoir pousser sur ce dépôt.

### Initialiser le projet (une seule personne)

- Téléchargez le livrable `git-legends.zip` sur MyGES et décompressez-le.
- Initialisez un dépôt Git dans ce dossier.
- Configurez le dépôt distant à partir des informations de votre dépôt GitHub, puis poussez le code.
- La branche principale doit s'appeler `main`.

Pensez à la notion de root commit : une seule personne initialise le dépôt en local et pousse le premier commit. Les autres membres clonent ensuite le dépôt, chacun de leur côté.

Si vous vous authentifiez avec une clé SSH, utilisez bien l'adresse SSH du dépôt et non l'adresse HTTPS.

Au premier push, le pipeline de déploiement se lance et échoue. C'est normal, c'est l'objet de la partie 2.

## Partie 2 : faire fonctionner le pipeline

Le déploiement est décrit dans `.github/workflows/deploy.yml`. Pour fonctionner, le pipeline a besoin de quatre informations :

| Nom | Contenu | Exemple |
|---|---|---|
| `CLASS_NAME` | Le nom de votre classe, en majuscules | `SRC2` |
| `GROUP_NAME` | Le numéro de votre groupe, de `G1` à `G15` | `G4` |
| `TEAM_MEMBERS` | Les prénoms et noms de tous les membres, séparés par des virgules | `Jean Dupont, Marie Martin, Paul Durand` |
| `AZURE_STORAGE_SAS_TOKEN` | Le jeton d'accès Azure de votre groupe | voir votre fiche d'accès |

Les valeurs de votre groupe sont sur votre fiche d'accès.

Le pipeline fourni est incomplet : `CLASS_NAME`, `GROUP_NAME` et `TEAM_MEMBERS` sont vides (lignes 21, 22 et 23 de `deploy.yml`). Corrigez-le pour qu'il récupère ces valeurs depuis la configuration de votre dépôt GitHub, et non en les écrivant en dur dans le fichier.

À vous de trouver où déclarer chacune des quatre informations dans GitHub, et comment le workflow y fait appel. Demandez-vous pour chacune si elle est sensible ou non.

Tant qu'il manque quelque chose, le pipeline échoue avec un message d'erreur. Lisez les logs, ils indiquent ce qui ne va pas.

**Ne passez à la partie 3 qu'une fois le site en ligne** à l'URL de votre fiche d'accès, avec vos noms.

## Partie 3 : faire évoluer le site en équipe

À partir de maintenant, chaque modification fusionnée dans `main` est déployée automatiquement. C'est ce que vous devez observer et vérifier.

### Les règles

- Chaque membre travaille sur sa propre branche, nommée `<votre-nom>/<nom-de-branche>`. Exemple : `lenoir/change-color-website`.
- Chaque membre fait au moins un commit sur le projet.
- Toute modification arrive dans `main` par une pull request sur GitHub.
- Après chaque fusion, vérifiez que le pipeline est passé et que votre modification est visible sur le site.
- Si un déploiement échoue, c'est à l'auteur de la modification de le réparer, par un nouveau commit.
- Les branches de chacun ne doivent pas être supprimées de GitHub, même après la fusion : elles servent à la correction.

### Que modifier ?

Pas besoin d'être développeur : la plupart des modifications se font en changeant du texte ou une valeur. Quelques idées, de la plus simple à la plus poussée.

**Le contenu du jeu** (`site/js/data.js`) :

- ajouter un rôle avec son pouvoir spécial, une manie, un objet fétiche ou une devise ;
- renommer les rangs ou changer leurs seuils ;
- ajouter un animal et un adjectif pour les noms d'équipe ;
- changer le nom des statistiques.

**L'apparence** (`site/css/style.css`) :

- changer les couleurs néon (`--neon-1`, `--neon-2`, `--neon-3`) ou la couleur de fond (`--bg`), en haut du fichier ;
- changer la taille du titre ou l'arrondi des cartes (`--radius`).

**Les textes de la page** (`site/index.html`) :

- la phrase d'aide au-dessus des cartes, le texte du pied de page, le titre de l'onglet.

**La documentation** (fichiers Markdown, à la racine du dépôt) :

- une section « Notre équipe » dans ce README, avec le rôle de chacun dans le projet ;
- un fichier qui explique, avec vos mots, ce que fait le pipeline de déploiement étape par étape ;
- un fichier de procédure : que faire si le déploiement échoue.

## Ce que vous devez obtenir

- [ ] Le dépôt `git-legends` est public, et son premier commit a été poussé par un seul membre.
- [ ] Le pipeline récupère ses quatre informations depuis la configuration du dépôt, et aucune n'est écrite en dur.
- [ ] Le site est en ligne à l'URL de votre fiche d'accès, avec votre classe, votre groupe et tous les membres de l'équipe.
- [ ] Chaque membre a travaillé sur sa propre branche et a fait au moins un commit.
- [ ] Toutes les branches ont été fusionnées dans `main` via des pull requests sur GitHub.
- [ ] Chaque fusion a déclenché un déploiement, et le dernier est réussi.
- [ ] La modification de chaque membre est visible sur le site en ligne.
- [ ] Toutes les branches des membres sont toujours présentes sur GitHub.
- [ ] Aucune information sensible n'apparaît dans le code ni dans l'historique Git.

## Le projet

```text
.
├── .github/workflows/deploy.yml   pipeline de déploiement
└── site/
    ├── index.html
    ├── favicon.svg
    ├── css/style.css              apparence
    └── js/
        ├── config.js              valeurs de démo
        ├── data.js                contenu du jeu : rôles, manies, devises
        ├── generator.js           génération des cartes à partir des noms
        └── app.js                 affichage des cartes
```

Le site fonctionne sans serveur : vous pouvez l'ouvrir directement dans un navigateur pour le tester, avec des membres de démo.

## Règles

- Ne modifiez pas `STORAGE_PREFIX` dans le workflow.
- Le jeton d'accès est propre à votre groupe : ne le partagez pas et ne l'écrivez dans aucun fichier.
- Toutes les équipes partent du même code : comparez vos cartes sur le portail de votre classe.

aurelien
