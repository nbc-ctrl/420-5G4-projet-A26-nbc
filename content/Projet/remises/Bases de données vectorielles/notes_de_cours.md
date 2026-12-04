+++
title = "Notes de cours"
weight = 2
+++

## Les bases de données vectorielles

### Introduction aux bases de données vectorielles 

Les bases de données vectorielles prédatent l'éclosion en popularité de l'IA générative. Contrairement à ce que l'on pourrait penser, c'est une technologie qui n'est pas dépendante de l'IA. Cependant, l'IA rend cette technologie significativement plus efficace, ce qui explique son essor dans le domaine de la science des données depuis quelques années. Sans oublier son expansion commerciale (Pinecone, Weaviate, Qdrant, Milvus, ...). 

L'on peut définir les bases de données vectorielles, en termes simplistes, comme étant un sytème de données qui stocke un ensemble de données en les représentant par des vecteurs multidimensionnels. Ces données ne sont pas obligées d'être du texte. Ces données peuvent aussi être des images, des vidéos, des audios et plus encore.

En représentant les données par des vecteurs, on facilite la recherche _par similarité_ dans la base de données. C'est-à-dire que l'on peut trouver des valeurs dans notre base de données qui _ressemblent_  à notre requête sans exactement y correspondre. Comment? Eh bien, il faut comprendre que la requête est aussi transformée en vecteur. Ainsi, par des calculs de mesure de distances sur les vecteurs, l'on peut trouver les vecteurs les plus proches du vecteur de notre requête. Par conséquent, l'on trouve les données dont la _signification_ est similaire à notre requête.

#### RAPPEL : Qu'est-ce qu'un vecteur ?

/*courte explication, illuster un vecteur dans un graph (2d, 3d), parler des dimensions, montrer un exemple de vecteur en pyhton. C'est tout!!*/

Pour pouvoir bien comprendre les bases de données vectorielles, il est impératif de bien saisir ce qu'est un vecteur.

> [!TIP] Un vecteur
>  Point ayant un sens et une direction selon au moins deux

#### Les définitions

| Terme | Définition
|-----|---------------
| Embedding | /**/
| Base de données | /**/
| RAG | /**/
| Mesures de distances | /**/

---

### Les bases de données traditionnelles et les bases de données vectorielles

#### Quelle est la différence ?

/*expliquer*/

#### Lequel utiliser ?

/*(**cas pertinents**, pourquoi utiliser l'un plutôt que l'autre, quand est-ce de l'_overkill_)*/

#### Combinaison des bases de données traditionnelles et des bases de données vectorielles

/*expliquer*/

/*conclusion, l'un n'est pas meilleur que l'autre, dépend des cas, et parfois vectoriell peut vrm être overkill*/

---

### Les processus impliqués dans les bases de données vectorielles
1. /*étape 1*/
1. /*étape 2*/
1. /*étape 3*/
1. /*étape 4*/
1. /*étape 5*/
1. /*étape 6*/

#### La préparation des données

/*expliquer*/

#### Le _filtering_

/*expliquer*/

#### Le _embedding_

/*expliquer*/

#### Le stockage dans la base de données

/*expliquer*/

#### Les recherches dans la base de données

/*Expliquer en quelques phrases comment se passe une requête : (prompt --> embedding)*/

##### Calculs - Produit scalaire

/*Formule + explication du calcul + quand utilisé*/

##### Calculs - Similarité cosinus

/*Formule + explication du calcul + quand utilisé*/

##### Calculs - Distance euclidienne

/*Formule + explication du calcul + quand utilisé*/

---

### Est-il possible d'introduire des biais lors du _embedding_ ?

/*expliquer*/

---

### Bibliographie




