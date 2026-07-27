# SM — Projet d'Exploration des LLMs & Tokenization

## Description
**SM** est un projet d'exploration et d'expérimentation autour des modèles de langage (LLMs) et de la tokenization. Il sert de terrain de test pour manipuler différents tokenizers, interagir avec plusieurs fournisseurs de LLM (OpenAI, Groq, Ollama), et réaliser des tâches de NLP comme l'analyse de sentiments ou la description d'images.

Le projet est organisé autour d'un notebook Jupyter (`sma.ipynb`) qui contient l'ensemble des expériences.

## Fonctionnalités explorées

* **Tokenization avec tiktoken :**
  * Encodage de texte (français et anglais) avec différents tokenizers : `o200k_base` (utilisé par GPT-4o) et `cl100k_base` (utilisé par GPT-3.5, GPT-4).
  * Décodage token par token pour visualiser comment le texte est découpé.
  * Export du vocabulaire `cl100k_base` vers un fichier CSV (`mergeable_ranks.csv`) avec les tokens, leur décodage et leur rang.
* **Intégration de fournisseurs LLM via LangChain :**
  * OpenAI — ChatOpenAI avec les modèles `gpt-4o` et `gpt-5.2`
  * Ollama — ChatOllama avec le modèle `qwen3.5:cloud`
  * Groq — ChatGroq avec `openai/gpt-oss-120b`
  * Chargement des clés API via variables d'environnement (`.env`)
* **Analyse d'images :**
  * Encodage d'une image (`download.png`) en base64.
  * Envoi de l'image à GPT-4o pour analyse et description.
* **Analyse de sentiments (Zero-shot Aspect-based) :**
  * Création d'un prompt système pour analyser les avis sur des ordinateurs portables.
  * Aspects ciblés : screen (écran), keyboard (clavier), pad (touchpad).
  * Polarité retournée sous format JSON structuré (positive, negative, neutral).
  * Parsing et exploitation du résultat JSON.
* **Génération d'images (expérimentation) :**
  * Tentative d'utilisation de `bind_tools` avec GPT-5.2 pour la génération d'images.

## Structure du projet

```text
SM/
├── main.py                  # Point d'entrée simple (Hello from sm!)
├── sma.ipynb                # Notebook principal contenant toutes les expériences
├── mergeable_ranks.csv      # Vocabulaire exporté du tokenizer cl100k_base (~100k tokens)
├── download.png             # Image test pour l'analyse d'images
├── pyproject.toml           # Configuration du projet (dépendances, métadonnées)
├── README.md                # Ce fichier
├── .gitignore               # Fichiers ignorés par Git
├── .python-version          # Version Python spécifiée
└── uv.lock                  # Lockfile généré par uv
```

## Prérequis

* **Python** >= 3.11
* **uv** (gestionnaire de paquets rapide en Python)
* **Clés API** pour les services utilisés :
  * OpenAI (modèles GPT)
  * Groq (modèle openai/gpt-oss-120b)
* *Optionnel :* Ollama (modèle qwen3.5:cloud en local)

## Installation

```bash
# Cloner le dépôt
git clone <url-du-repo>
cd SM

# Créer un environnement virtuel avec uv
uv venv

# Installer les dépendances
uv sync
```

## Configuration des variables d'environnement

Créez un fichier `.env` à la racine du projet et ajoutez vos clés :

```env
OPENAI_API_KEY=votre_clé_openai
GROQ_API_KEY=votre_clé_groq
```

## Utilisation

**Lancer le notebook :**
```bash
uv run jupyter notebook sma.ipynb
```

**Exécuter le script principal :**
```bash
uv run python main.py
```
