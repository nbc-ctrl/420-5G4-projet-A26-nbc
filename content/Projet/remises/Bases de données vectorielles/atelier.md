+++
title = "Atelier"
weight = 3
+++

<div style="text-align: center; font-size: 28px; font-weight: bold;">
  <a href="https://github.com/nbc-ctrl/activite-bd-vect.git"><i class="fa-brands fa-github"></i> Dépot Github du projet</a>
</div>

# Laboratoire de création de petite base de données vectorielle

_Ce laboratoire reprend le tutoriel_ [Building a tiny vector store from scratch](https://dev.to/vivekalhat/building-a-tiny-vector-store-from-scratch-59ep) _de Vivek Alhat._

## Objectif

**Création d'une petite base de données vectorielle pour un mini système RAG.**

Apprenez à préparer un environnement pour créer une mini base de données vectorielle pour une petit système RAG qui contiendra comme ressource un document que vous créerez.

## Scénario

Vous devrez créer une mini base de données vectorielle qui sera utilisée dans un petit système RAG que vous définirez. Ce sytème RAG n'aura comme ressource qu'un texte sur un type d'information de votre choix.

## Votre rôle

Pour suivre cet atelier vous devrez coder le tout dans un fichier jupyter Notebook (vous pouvez consulter les [notes sur Jupyter Notebook](https://coursinfo.ca/420-5G4/base-de-connaissances/python/notebook/index.html)) ou tout simplement dans un fichier _.py_. Toutefois, dans les deux cas, vous devrez commenter chaque bloque de code et l'expliquer. Vous pouvez regarder le corrigé dans le répertoire github pour savoir à quoi devrait ressembler vos sorties de code, mais les explications des blocs de code doivent être dans vos mots.

## Étape 1 : Préparation de vos ressources

Préparez le données que votre petit système RAG utilisera.

### 1.1 Choisir le type d'information

Choisissez les règles d'un jeu, le résumé d'un livre, une recette de pain ou tout autre type d'information. Puis copier le texte que vous trouvez à ce sujet.

### 1.2 Formattez le texte

Copiez-coller le texte trouvé dans un fichier `.txt`, **puis séparez les informations en bloc en les divisant par des sauts de ligne**.

{{% expand title="Exemple de texte formatté" %}}

**_N'utilisez pas le même texte que celui donné en exemple ici!_**

Texte tiré de la [page wikipédia sur le jeu Taboo](https://fr.wikipedia.org/wiki/Taboo).

```text
Taboo est un jeu de société qui se joue en deux équipes, avec au moins quatre joueurs.

Le jeu a été créé en 1990 par Brian Hersch et Bernard Bougrèle ; il est édité par MB.

Règles

Le but du jeu est de faire deviner un mot à ses coéquipiers sans utiliser certains mots interdits ou tabous.

Il se joue avec un paquet de cartes sur lesquelles sont inscrits des mots à faire deviner et la liste des cinq mots interdits.

Chacune des deux équipes a, à son tour, un temps donné pour deviner un maximum de mots. Si le joueur qui fait deviner se trompe et utilise un mot tabou ou bien un mot dérivé soit du mot à faire deviner soit d'un des mots tabous, la carte en cours, plus une autre carte déjà devinée, sont retirées des gains de son équipe.

Lorsqu'une équipe fait deviner, l'autre surveille, grâce à un sablier, le temps écoulé et vérifie qu'aucun mot interdit n'est utilisé.

Un mot taboo prononcé ou une traduction compte -1 point.
```

### 1.3 Enregistrez le fichier

Enregistrez ce fichier de texte formatté dans un dossier à la racine de votre projet. Vous nommerez le dossier `exemple` et vous nommerez votre fichier texte sans chiffres ni caractères spéciaux.

{{% /expand %}}

## Étape 2 : Préparation de votre environnement

### 2.1 Créez votre environnement `venv`

Commencez par préparer votre environnement. Afin de ne pas faire d'installation globale sur votre machine (voir les [notes de cours sur `venv`](https://coursinfo.ca/420-5G4/base-de-connaissances/python/venv/index.html)), ce qui pourrait créer des conflits avec les installations déjà sur votre machine pour vos autres projets `python`, créez un environnement virtuel avec les commandes suivantes :

#### Windows

```shell
py -m venv .venv # création de l'environnement
.venv\Scripts\Activate.ps1 # activation de l'environnement
```

#### Ubuntu

```shell
python3 -m venv .venv # création de l'environnement
source .venv/bin/activate # activation de l'environnement
```

### 2.2 Installez les dépendances

Installez les dépendances nécessaires au laboratoire avec les commandes suivantes (sachant que vous aurez besoin de `numpy`, `sentence-transformers`, `ollama`, `helpers` et `ipywidgets`.
) :

```shell
pip install <nom-de-la-dependance>
```

Installez également Ollama et téléchargez le modèle llama3 (ou d'[autres modèles plus légers comme llama3.2:1b et llama3.2:3b](https://lumadock.com/tutorials/ollama-hardware-requirements)) avec les commandes suivantes :

#### Windows

```shell
irm https://ollama.com/install.ps1 | iex
ollama pull llama3
```

#### Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3
```

### 2.3 Exportez la liste de vos dépendances

Une fois les installations terminées, executées ces commandes pour exporter la liste des dépendances installées :

```shell
pip freeze > requirements.txt
```

(Que vous pourrez utiliser pour réinstaller les dépendances sur une autre machine avec la commande suivante : `pip install -r requirements.txt`)

Ensuite, lorsque vous allez rouler votre premier bloc de code de python, vous serez sollicités à sélectionner un environnement oèu rouler python. Sélectionnez _Python Environments..._.

## Étape 3 : Préparez le nécessaire pour votre classe `EntrepotVecteurs`

### 3.1 Ajoutez vos _imports_

Vous aurez besoin de la bibliothèque `numpy` pour les calculs mathématiques et de `sentence_transformers` pour l'embedding.

```python
import numpy as np
from sentence_transformers import SentenceTransformer
```

### 3.2 Créez la fonction de mesure de distances entre vecteurs

Vous utiliserez cette fonction pour calculer la similarité entre votre vecteur de requête et vos données transformées en vecteur. Nous utiliserons la formule de similarité cosinus : `cos(θ) = (A · B) / (||A|| * ||B||)`. On retourne un nombre fini de vecteur qui est précisé par la valeur qui sera attribuée au paramètre `top_k`.

```python
def cosine_similarity(entrepot_embeddings, requete_embedding, top_k):
  dot_product = np.dot(entrepot_embeddings, requete_embedding)
  magnitude_a = np.linalg.norm(entrepot_embeddings, axis=1)
  magnitude_b = np.linalg.norm(requete_embedding)

  similarity = dot_product / (magnitude_a * magnitude_b)

  sim = np.argsort(similarity)
  top_k_indices = sim[::-1][:top_k]

  return top_k_indices
```

## Étape 4 : Création de la classe `EntrepotVecteurs`

La classe `EntrepotVecteurs` comprendra un attribut `entrepot` où sera stocké un tableau NumPy de vecteurs, ainsi qu'un attribut embeddeur qui contiendra le modèle d'embedding chargé de transformer les données en vecteurs. **Il est impératif de stocker le modèle d'embedding dans la classe, car vous devrez utiliser le même modèle à la fois pour les données et pour les requêtes afin qu'elles se trouvent dans le même espace vectoriel, ce qui est absolument nécessaire pour préserver la cohérence de la recherche sémantique.**

### 4.1 Créez le constructeur de votre classe

```python
class EntrepotVecteurs:
  def __init__(self, embeddeur) -> None:
    self.entrepot : np.ndarray = None
    self.embeddeur: SentenceTransformer = embeddeur
```

### 4.2 Créez la méthode d'ingestion-à-embedding dans votre classe

**Dans le même bloc de code où vous avez créé votre classe, et au même niveau que votre constructeur,** créez la méthode qui va ingérer des documents puis les placer dans un tableau numPy et qui va ensuite passer ce tableau à l'embeddeur pour qu'il les transforme en vecteurs et les déposer dans l'entrepôt de vecteurs de votre classe.

```python
def ingerer_docs_pour_embedding(self, docs):
  self.docs = np.array(docs)
  self.entrepot = self.embeddeur.encode(self.docs)
  return f"{len(docs)} documents ingérés par l'embeddeur"
```

### 4.3 Créez la fonction de recherche sémantique

**Dans le même bloc de code où vous avez créé votre classe, et au même niveau que votre constructeur,** créez la fonction qui s'occupera d'encoder un requête **avec le _même_ modèle d'embedding** utilisé pour transformer nos données en vecteur.

```python
def recherche_semantique(self, requete, top_k=3):
  matches = list()
  r_embedding = self.embeddeur.encode(requete)
  top_k_indices = cosine_similarity(self.entrepot, r_embedding, top_k)
  for i in top_k_indices:
    matches.append(self.docs[i])
  return matches
```

## Étape 5 : Utilisation de votre mini base de données vectorielle

Vous allez implémenter un système RAG avec la classe que vous avez créée (`EntrepotVecteurs`) ainsi que ses fonctions.

### 5.1

### 5.2 Ajoutez vos imports et filtrez les avertissements

```python
def recherche_semantique(self, requete, top_k=3):
  matches = list()
  r_embedding = self.embeddeur.encode(requete)
  top_k_indices = cosine_similarity(self.entrepot, r_embedding, top_k)
  for i in top_k_indices:
    matches.append(self.docs[i])
  return matches
```
