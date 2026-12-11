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

## Étape 1 : Préparation de votre environnement

### 1.1 Créez votre environnement `venv`

Commencez par préparer votre environnement. Afin de ne pas faire d'installation globale sur notre machine (voir les [notes de cours sur `venv`](https://coursinfo.ca/420-5G4/base-de-connaissances/python/venv/index.html)), ce qui pourrait créer des conflits avec les installations déjà sur votre machine pour vos autres projets `python`, créez un environnement virtuel avec les commandes suivantes :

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

### 1.2 Installez les dépendances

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

### 1.3 Exportez la liste de vos dépendances

Une fois les installations terminées, executées ces commandes pour exporter la liste des dépendances installées :

```shell
pip freeze > requirements.txt
```

(Que vous pourrez utiliser pour réinstaller les dépendances sur une autre machine avec la commande suivante : `pip install -r requirements.txt`)

Ensuite, lorsque vous allez rouler votre premier bloc de code de python, vous serez sollicités à sélectionner un environnement oèu rouler python. Sélectionnez _Python Environments..._.
