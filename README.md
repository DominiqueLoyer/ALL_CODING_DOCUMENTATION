# ALL_CODING_DOCUMENTATION
# 📊 Analyse Complète de Vos Programmes

> **Répertoire analysé** : `/Users/bk280625/documents041025/MonCode`  
> **Nombre de fichiers** : 221 fichiers (Python, R, notebooks, shell scripts, HTML)  
> **Date d'analyse** : 17 janvier 2026

---

## 📋 Tableau d'Analyse des Programmes

### 🐍 Scripts Python

| Nom du Programme | Description | Commandes Principales | Explications | Autres Use Cases |
|------------------|-------------|----------------------|--------------|------------------|
| **organisateur.py** | Organisateur de fichiers avec détection de doublons et classification IA via Google Gemini API | `calculate_hash()`, `find_duplicates()`, `classify_file_custom()`, `classify_and_copy_files()` | • `calculate_hash()` : Calcule le hash SHA-256 d'un fichier pour identifier les doublons • `find_duplicates()` : Parcourt récursivement un dossier et regroupe les fichiers par hash • `classify_file_custom()` : Utilise l'API Gemini pour classifier un fichier selon des catégories UQAM • `classify_and_copy_files()` : Crée des copies dans des dossiers thématiques | • Archivage de bibliothèques numériques • Organisation de projets de recherche • Préparation de sauvegardes • Tri de téléchargements |
| **classifierv1806.py** | Version avancée avec système de mémoire persistante JSON pour classification intelligente | `load_memory()`, `save_memory()`, `learn_structure_from_path()`, `propose_categories_with_ai()`, `validate_categories()` | • `load_memory()` : Charge les catégories et classifications mémorisées depuis un fichier JSON • `learn_structure_from_path()` : Apprend les catégories existantes depuis Obsidian/Notion • `propose_categories_with_ai()` : Interroge l'IA par lots de 75 fichiers avec retry automatique • `validate_categories()` : Interface interactive pour valider les catégories proposées | • Catalogage automatique de documents • Gestion de bases documentaires • Synchronisation avec PKM (Obsidian/Notion) • Classification de cours universitaires |
| **translator.py** | Application Streamlit de traduction FR→EN avec modèles Hugging Face et extraction PDF | `load_model()`, `extract_text_from_pdf()`, `translate_text()` | • `load_model()` : Charge un modèle fine-tuné depuis Hugging Face Hub avec cache Streamlit • `extract_text_from_pdf()` : Extrait le texte d'un PDF via PyMuPDF (fitz) • `translate_text()` : Traduit paragraphe par paragraphe avec barre de progression | • Traduction de rapports scientifiques • Localisation de contenu web • Traduction de thèses/mémoires • Préparation de publications internationales |
| **sys-cred-Python-27avril2025.py** | Système hybride d'évaluation de crédibilité combinant NLP, règles logiques et explicabilité LIME | `preprocess()`, `rule_based_analysis()`, `nlp_analysis()`, `calculate_overall_score()`, `verify_information()` | • `rule_based_analysis()` : Détecte les marqueurs linguistiques (sensationnalisme, certitude, doute) • `nlp_analysis()` : Analyse de sentiment, détection de biais, NER • `calculate_overall_score()` : Score pondéré basé sur réputation source, âge domaine, biais • LIME : Explicabilité des prédictions de sentiment | • Détection de fake news • Analyse de crédibilité de sources • Évaluation de publications académiques • Audit de contenu journalistique |
| **doublon.py** | Interface graphique Tkinter pour trouver et supprimer les fichiers dupliqués | `calculate_hash()`, `find_duplicate_files()`, `delete_files()`, `DuplicateFinderApp()` | • `calculate_hash()` : Hash SHA-256 par blocs pour les gros fichiers • `find_duplicate_files()` : Scan récursif avec barre de progression • `DuplicateFinderApp()` : GUI complète avec Treeview coloré (vert=original, rouge=doublon) | • Nettoyage de disque dur • Audit de stockage cloud • Préparation avant migration • Libération d'espace sur SSD |
| **backend_flask.py** | API REST Flask pour le système de vérification de crédibilité | `verify_endpoint()`, Route `/api/verify` POST | • Expose le système de crédibilité via une API REST • Reçoit du texte/URL et retourne un rapport JSON | • Backend pour applications web • Intégration dans des pipelines CI/CD • API de scoring pour plugins navigateur |
| **Gemini_Export.py** | Exportateur Selenium pour sauvegarder des conversations Gemini en PDF | `setup_driver()`, `discover_gemini_urls()`, `export_chat_to_pdf()` | • Automatise le navigateur Chrome pour capturer les conversations • Génère des PDF à partir des pages web | • Archivage de sessions IA • Documentation de recherche • Backup de prompts importants |
| **downloadColab.py** | Téléchargeur de notebooks Google Colab via l'API Google Drive | `main()` avec OAuth, `MediaIoBaseDownload` | • Authentification OAuth2 avec Google • Téléchargement en batch des notebooks .ipynb | • Backup automatique de notebooks • Synchronisation locale/cloud • Migration de projets Colab |

---

### 📊 Scripts R

| Nom du Programme | Description | Commandes Principales | Explications | Autres Use Cases |
|------------------|-------------|----------------------|--------------|------------------|
| **tweets.R** | Extraction et analyse de sentiments Twitter | `setup_twitter_oauth()`, `searchTwitter()`, `get_nrc_sentiment()`, `wordcloud()` | • Connexion API Twitter avec tokens OAuth • Recherche de tweets par mot-clé • Analyse des émotions via lexique NRC • Visualisation en nuage de mots | • Monitoring de marques • Analyse de campagnes politiques • Veille concurrentielle |
| **ARIMA.R** | Prévision de séries temporelles avec modèle ARIMA | `ts()`, `decompose()`, `auto.arima()`, `forecast()` | • Conversion en objet time series • Décomposition tendance/saisonnalité • Sélection automatique des paramètres ARIMA • Prévision avec intervalles de confiance | • Prévision de ventes • Prédiction de trafic web • Planification financière |
| **misc.R** | Collection de scripts ML et analytics | `rpart()`, `nnet()`, Census data processing | • Arbres de décision CART • Réseaux de neurones basiques • Manipulation de données Census | • Projets académiques variés • Apprentissage de techniques ML |

---

### 🐚 Scripts Shell

| Nom du Programme | Description | Commandes Principales | Explications | Autres Use Cases |
|------------------|-------------|----------------------|--------------|------------------|
| **clean_obsidian_smart.sh** | Nettoyage intelligent de coffres Obsidian avec comparaison hash | `find`, `md5`, `comm`, génération rapport | • Compare les hash entre deux coffres • Identifie les fichiers uniques à chaque coffre • Génère un rapport de consolidation | • Fusion de vaults Obsidian • Cleanup après synchronisation • Audit de notes |
| **deduplicate.sh** | Déduplication intelligente avec règles de sélection | `fdupes`, `sips`, `qpdf`, scoring de fichiers | • Trouve les doublons avec fdupes • Score les fichiers selon qualité/résolution • Sélection intelligente du "meilleur" fichier | • Nettoyage du Bureau macOS • Maintenance de bibliothèques photo • Archivage avant backup |

---

### 📓 Notebooks Jupyter (Principaux)

| Nom du Programme | Description | Use Case Principal | Autres Use Cases |
|------------------|-------------|-------------------|------------------|
| **VF_TALN_projet1_TREC_5juin25.ipynb** | Projet TALN avec Pyserini et Lucene pour recherche documentaire | Cours DIC9345 UQAM | Indexation de corpus, moteur de recherche |
| **Analyse_Thématique_des_Conversations_Gemini.ipynb** | Analyse thématique de conversations avec Kaggle | Recherche sur conversations IA | Clustering de textes, topic modeling |
| **tweet_election2020(fonctionnait).ipynb** | Analyse de tweets de l'élection 2020 | Analyse politique | Sentiment analysis, data viz |
| **ollama_chatbox_16fév25.ipynb** | Chatbox avec Ollama sur Colab | IA locale gratuite | Expérimentation LLM, prototypage |
| **classementgoogletakeout-11juil25.ipynb** | Classement de données Google Takeout | Organisation données personnelles | Backup automation, data mining personnel |

---

## 📅 Système de Rappels Quotidiens

> **Programme du jour** : Chaque jour, un programme différent vous sera présenté avec le code complet et les étapes d'exécution.

### Calendrier des 7 premiers jours

| Jour | Programme | Thème |
|------|-----------|-------|
| **Jour 1** | `organisateur.py` | Organisation de fichiers |
| **Jour 2** | `classifierv1806.py` | Classification IA avec mémoire |
| **Jour 3** | `translator.py` | Traduction automatique |
| **Jour 4** | `sys-cred-Python-27avril2025.py` | Vérification de crédibilité |
| **Jour 5** | `doublon.py` | Détection de doublons GUI |
| **Jour 6** | `tweets.R` | Analyse Twitter |
| **Jour 7** | `clean_obsidian_smart.sh` | Nettoyage Obsidian |

---

## 🚀 Rappel Jour 1 : organisateur.py

### Description

Organisateur de fichiers avec détection de doublons et classification IA via Google Gemini API. Ce programme analyse un dossier, identifie les fichiers en double, et classe automatiquement les fichiers selon des catégories UQAM.

### Étapes d'Exécution

#### Prérequis

```bash
# 1. Installer les dépendances
pip install requests

# 2. Obtenir une clé API Google AI Studio
# Aller sur : https://aistudio.google.com/apikey
```

#### Exécution

```bash
# 3. Exécuter le programme
cd /Users/bk280625/documents041025/MonCode
python organisateur.py
```

#### Utilisation

1. Le programme vous demandera de **glisser-déposer un dossier** dans le terminal
2. Il recherchera les doublons et affichera la progression
3. Il renommera intelligemment les fichiers (meilleur nom)
4. Il créera un dossier **"Classement (Copies)"** avec les fichiers triés par catégorie

### Code Complet (extrait principal)

```python
import os
import hashlib
import requests
import shutil
from collections import defaultdict

def calculate_hash(filepath, block_size=65536):
    """Calcule le hash SHA-256 d'un fichier."""
    sha256 = hashlib.sha256()
    try:
        with open(filepath, 'rb') as f:
            while True:
                data = f.read(block_size)
                if not data:
                    break
                sha256.update(data)
        return sha256.hexdigest()
    except IOError:
        return None

def find_duplicates(folder):
    """Trouve les fichiers en double."""
    hashes = defaultdict(list)
    for dirpath, _, filenames in os.walk(folder):
        for filename in filenames:
            filepath = os.path.join(dirpath, filename)
            if not os.path.islink(filepath) and os.path.getsize(filepath) > 0:
                file_hash = calculate_hash(filepath)
                if file_hash:
                    hashes[file_hash].append(filepath)
    return {h: p for h, p in hashes.items() if len(p) > 1}

def classify_file_custom(filepath, categories, apiKey):
    """Utilise l'IA pour classer un fichier."""
    filename = os.path.basename(filepath).lower()
    
    # Classification par mots-clés d'abord
    for category_name, keywords in categories.items():
        for keyword in keywords:
            if keyword in filename:
                return category_name

    # Sinon, demander à l'IA
    prompt = f"Classe le fichier '{filename}' dans une de ces catégories : {list(categories.keys())}. Réponds avec le nom de la catégorie."
    payload = {"contents": [{"role": "user", "parts": [{"text": prompt}]}]}
    apiUrl = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={apiKey}"
    
    response = requests.post(apiUrl, json=payload, timeout=15)
    result = response.json()
    return result.get('candidates')[0]['content']['parts'][0]['text'].strip()

# Catégories UQAM
categories = {
    "UQAM - DIC9345 - TALN": ["dic9345", "taln"],
    "UQAM - DIC9251 - Modélisation": ["dic9251"],
    "Thèse de doctorat": ["thèse", "these"],
    "À Classer Manuellement": []
}
```

> [!WARNING]
> **Clé API requise** : Ajoutez votre clé API Google AI Studio à la ligne 134 du fichier avant d'exécuter.

---

> **Demain** : Programme `classifierv1806.py` - Classification avec mémoire persistante
