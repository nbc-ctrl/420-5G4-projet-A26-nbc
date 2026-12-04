# Clonez le dépot

Ce site utilise de le thème relearn. Cette dépendance est mise comme un sous module.

`$ git clone --recurse-submodules <url>`

Autrement après un clone simple :

`$ git submodule init`

`$ git submodule update`

Si vous oubliez cette étape, la commande `$ hugo serve` retournera une erreur.

# Testez vos changements

Ce site Hugo a besoin de la version 148.1 minimum à cause de sa dépendance au thème relearn.

Créez un dev container avec vscode en utilisant le Dockerfile fourni :

1. `ctrl+shift+p`
1. Dev Containers: Open Folder in Container...
1. Sélectionnez le dossier racine de ce projet et cliquez sur **Ouvrir** (_Open_).
1. add configs to workspace
1. From 'Dockerfile'
1. ok
1. ok

Faites vos modifications dans la partie `content` du site.

> [!warning]
> N'ajoutez pas de fichiez volumineux au dépot. Maximum 1Mo pour une image.
>
> Git est fait pour gérer du texte, les gros fichiers binaire endommage les performances du dépot.
>
> Si vous devez joindre un fichier volumineux, stockez le quelque part en ligne, et faite un lien vers votre fichier.

Dans un terminal du dev container, vous pouvez taper la commande suivante :
`$ hugo serve`

Vous aurez un serveur web de test disponible à l'adresse http://127.0.0.1:1313/420-5G4/

> [!TIP]
> Le script `start_hugo.sh` peut vous servir d'inspiration si vous souhaitez exécuter votre container manuellement (hors de vscode).
> L'image du script à été construite avec `docker build -t hugo_relearn .`

# Idée générale du laboratoire

Avec Jupiter Notebook (au autre, à déterminer plus tard), faire une petite base de données vectorielles, et créer une liste de données (images, sons, phrases), convertir les données en vecteurs, visualiser les vecteurs (observer les dimensions, et les voirs dans un graphique), et insérer les vecteurs dans la base de données, puis faire une recherche dans la liste de données par mots clés et ensuite faire une recherche dans la base de données vectorielles par recherche vectorielle.
Utiliser l'[article de Vivek Alhat sur dev.to](https://dev.to/vivekalhat/building-a-tiny-vector-store-from-scratch-59ep) comme guide. Sera labo de type _retaper le code_.
**Avec Jupiter Notebook (fichier de base fourni, texte déjà dans le fichier)**
- Créer notre classe Pixie qui sera le vector store de nos données. Il comprendra le store pour stocker nos données qui ont été transformées par embedding, ainsi que le modèle d'embedding utilisé (c'est très important de la stocker! (écrire pourquoi dans l'éconcé du lab))
- Créer la méthode d'ingestion-à-embedding de nos données dans la classe Pixie
- Créer la méthode de similarité cosinus de nos données dans la classe Pixie
- Créer la méthode de recherche dans la classe Pixie
- Utiliser la classe créée pour faire des requêtes auprès de notre liste de documents (qui seront fournis)
> Si cela ne suffit pas :
> Avant de faire la base de données vectorielles, simuler  ~avec des maths simples~ la logique avec python ce que l'IA fait avec la liste de données. Sera labo de type _créer son propre code (en partie)_ :
> **Avec Jupyter Notebook (fichier créé par l'élève)**
> - `TEXT` : préparer une liste de mots de thèmes commun (ex: rouge, vert, magenta, turquoise, maron, pourpre, mauve, etc.)
> - `TEXT` : définir au moins 3 axes/échelles pour ces mots (ex: « rougicité », « jaunicité », « bleuicité »)
> - `TEXT` : Pour chaque mot de la liste, donner un chiffre représentatif pour chacun des axes (ex : ROUGE : rougicité-10, jaunicité-0, bleuicité-0).
> - `PYTHON` : définir chacun de ces mots par un tableau (`rouge = [10, 0, 0]`)
> - `TEXT` : Comme requête, choisir un mot qui ne fait pas parti de la liste, mais qui est synonyme ou proche du mot (ex: orange)
> - `TEXT` : donner un chiffre représentatif pour chacun des axes (ex : ROUGE : rougicité-8, jaunicité-8, bleuicité-0).
> - `PYTHON` : placer en ordre ces chiffres dans un tableau (`orange = [8, 8, 0]`)
> - `PYTHON` : représenter toutes ces listes de chiffres dans un diagramme avec trois axes ([matplotlib](https://www.sfu.ca/~jtmulhol/py4math/linalg/np-plot-vec/), [mplot3d](https://jakevdp.github.io/PythonDataScienceHandbook/04.12-three-dimensional-plotting.html))
> - `TEXT` : En observant le graphique, éstimez quels seront les 3 vecteurs les plus proches de la requête.
> - `PYTHON` : Calculer la distance euclidienne entre chacun des vecteurs et le vecteur requête et les classer (fournir le code pour la fonction de calcul de distance euclidienne ?)
> - `PYTHON` : Calculer la similarité cosinus entre chacun des vecteurs et le vecteur requête et les classer (fournir le code pour la fonction de calcul de similarité cosinus ?)
> - `PYTHON` : Calculer le produit scalaire entre chacun des vecteurs et le vecteur requête et les classer (fournir le code pour la fonction de calcul de produit scalaire ?)
> - `TEXT` : Déterminer quelle mesure à pu donner les résultats les plus représentatifs de la réalité et justifier (quelle mesure à retourner le mot véritablement le plus proche de la requête)
> _possiblement fournir une liste de mot ainsi que la liste de vecteurs associés si trop long_

> Et si cela ne suffit pas :
> Faire un exercice de préparation de données avant insertion dans la BD.

# Idées de sujet à explorer dans les notes de cours

- Insertion de biais dans le embedding ?
- Comparaison des BD traditionnelles vs BD vectorielles (**_problèmes_** résolus).
- Depuis quand existe les bases de données vectorielles ?
- Explication des calculs sur les vecteurs effectués lors de la recherche.
- Explication du processus :
  - Insertion des données dans la BD
  - Embedding
  - Recherche
  - Retour des données
- Quand faut-il utiliser les bases de données vectorielles (quand est-ce nécessaire et quand est-ce superflus) ?

Par ailleur
Premiers prompts et réponse avec un llm : (précisez le modèle et la version), et discussion.
Audit des citations : Ouvrez les sources citées par l’IA. Le modèle résume-t-il fidèlement l’article original ou extrapole-t-il des faits ?
Comparaison méthodologique : En quoi cette synthèse diffère-t-elle d’une recherche manuelle directe (documentation officielle, dépôts GitHub, moteurs classiques) ou de l’avis d’un second modèle ?
Source pivot : Avez-vous identifié une ressource de référence (guide officiel, spécification, article de fond, venant du llm ou d’un moteur de recherche) qui reprend la synthèse de l’IA en détail ?
Le corpus pour les notes de cours : Les sources primaires retenues (documentations, standards, billets d’ingénierie) et les raisons de votre choix.
quelques sources réseaux sociaux / chaine youtube, pas seulement des relais de produits commerciaux que vous pouvez consulter pour suivre les avancements de la technologie. L’état de la communauté est un bon indice sur technologie

syllabus, add filtering and embedding as two different chapteré, a chapter defining the terms that will come up more often (embedding, filtering, .........)
