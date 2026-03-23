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
# 📚 Documentation Complète du Système de Checkpoint

> **Auteur** : Documentation créée pour l'anniversaire de BK 🎂  
> **Date** : 20 janvier 2026  
> **Version** : 2.0

---

## 📋 Table des Matières

1. [Vue d'ensemble](#vue-densemble)
2. [Installation et Configuration](#installation-et-configuration)
3. [Module checkpoint_manager.py](#module-checkpoint_managerpy)
4. [Script organisateur.py](#script-organisateurpy)
5. [Améliorations Futures](#améliorations-futures)

---

## Vue d'ensemble

### 🎯 Objectif

Ce système permet d'exécuter des scripts de traitement de fichiers de longue durée (plusieurs heures) avec la possibilité de **reprendre après une interruption** (crash, fermeture manuelle, Ctrl+C, coupure de courant).

### 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    organisateur.py                          │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │   Étape 1    │──▶│   Étape 2    │──▶│   Étape 3    │    │
│  │   Hashing    │   │   Doublons   │   │ Classification│    │
│  └──────────────┘   └──────────────┘   └──────────────┘    │
│         │                                     │             │
│         ▼                                     ▼             │
│  ┌─────────────────────────────────────────────────┐       │
│  │            checkpoint_manager.py                 │       │
│  │  • Sauvegarde automatique (30 sec)              │       │
│  │  • Détection de checkpoint existant             │       │
│  │  • Gestion des interruptions (SIGINT/SIGTERM)   │       │
│  └─────────────────────────────────────────────────┘       │
│                          │                                  │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────┐       │
│  │     .organisateur_checkpoint.json               │       │
│  │  (fichier caché dans le dossier analysé)        │       │
│  └─────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

---

## Installation et Configuration

### Prérequis

- **Python 3.9+** (testé avec Python 3.14)
- **macOS, Linux ou Windows**

### Étape 1 : Créer un environnement virtuel

```bash
# Pourquoi un environnement virtuel ?
# - Isole les dépendances du projet de celles du système
# - Évite les conflits entre versions de bibliothèques
# - Recommandé par PEP 668 sur macOS avec Homebrew

cd /Users/bk280625/documents041025/MonCode

# Crée un dossier "organizer_env" contenant Python et pip isolés
python3 -m venv organizer_env
```

### Étape 2 : Activer l'environnement

```bash
# Sur macOS/Linux:
source organizer_env/bin/activate

# Sur Windows:
organizer_env\Scripts\activate

# Vous verrez "(organizer_env)" apparaître au début du prompt
# Cela signifie que Python utilisera maintenant ce dossier isolé
```

### Étape 3 : Installer les dépendances

```bash
# 'requests' est la seule dépendance externe
# Elle permet de faire des appels HTTP à l'API Gemini
pip install requests

# Pour vérifier l'installation:
pip list
# Devrait afficher: requests, certifi, charset-normalizer, idna, urllib3
```

### Étape 4 : Exécuter le script

```bash
python3 organisateur.py

# ⚠️ Important: toujours activer l'environnement AVANT d'exécuter le script
# Si vous ouvrez un nouveau terminal, refaites: source organizer_env/bin/activate
```

### Fichier requirements.txt (optionnel)

Créez ce fichier pour faciliter l'installation sur une autre machine :

```
requests>=2.28.0
```

Installation avec: `pip install -r requirements.txt`

---

## Module checkpoint_manager.py

Ce module est le cœur du système de reprise. Il peut être réutilisé dans n'importe quel script Python.

### Code complet annoté

```python
"""
checkpoint_manager.py - Gestionnaire de points de reprise pour scripts de longue durée
======================================================================================

POURQUOI CE MODULE ?
--------------------
Quand un script traite des milliers de fichiers pendant plusieurs heures,
une interruption (crash, Ctrl+C, redémarrage) fait perdre tout le travail.
Ce module sauvegarde régulièrement l'état du traitement dans un fichier JSON,
permettant de reprendre exactement là où on s'était arrêté.

PRINCIPE DE FONCTIONNEMENT :
---------------------------
1. Au démarrage, vérifie si un fichier .checkpoint.json existe
2. Si oui → propose de reprendre le travail précédent
3. Pendant le traitement → sauvegarde automatiquement toutes les 30 secondes
4. En cas d'interruption (Ctrl+C) → sauvegarde d'urgence avant de quitter
5. À la fin → supprime le fichier checkpoint (travail terminé)
"""

import os              # Manipulation de fichiers et chemins
import json            # Sérialisation des données en format JSON (texte lisible)
import time            # Mesure du temps pour les sauvegardes automatiques
import atexit          # Enregistrer une fonction à exécuter à la fermeture du programme
import signal          # Intercepter les signaux système (Ctrl+C, kill)
from datetime import datetime  # Horodatage des sauvegardes
from typing import Optional, Any, List, Dict, Set  # Annotations de type (documentation)


class CheckpointManager:
    """
    Gestionnaire de checkpoints pour scripts de traitement par lots.
    
    VOCABULAIRE :
    - Checkpoint : point de sauvegarde dans le traitement
    - Dirty : indique que des données ont changé depuis la dernière sauvegarde
    - Autosave : sauvegarde automatique déclenchée par un timer
    
    CYCLE DE VIE TYPIQUE :
    1. __init__() : configure le gestionnaire
    2. has_existing() + prompt_resume() : vérifie si on reprend un travail
    3. start() : démarre le compteur
    4. update() : appelé après chaque fichier traité
    5. complete() : nettoie le checkpoint à la fin
    """
    
    def __init__(self, checkpoint_dir: str, script_name: str, autosave_interval: int = 30):
        """
        Initialise le gestionnaire de checkpoint.
        
        PARAMÈTRES :
        ------------
        checkpoint_dir : str
            Le dossier où sera créé le fichier de checkpoint.
            Généralement le même dossier que celui qu'on analyse.
            Exemple : "/Users/bk280625/documents041025"
        
        script_name : str
            Identifiant unique du script. Utilisé pour nommer le fichier checkpoint.
            Permet d'avoir plusieurs scripts avec leurs propres checkpoints.
            Exemple : "organisateur" → crée ".organisateur_checkpoint.json"
        
        autosave_interval : int (défaut: 30)
            Nombre de secondes entre chaque sauvegarde automatique.
            30 secondes est un bon compromis entre :
            - Pas trop fréquent (évite de ralentir le traitement)
            - Assez fréquent (perd au maximum 30 sec de travail)
        """
        self.checkpoint_dir = checkpoint_dir
        self.script_name = script_name
        self.autosave_interval = autosave_interval
        
        # Construit le chemin du fichier checkpoint
        # Le point (.) au début rend le fichier caché sur Unix/macOS
        self.checkpoint_file = os.path.join(
            checkpoint_dir, 
            f".{script_name}_checkpoint.json"
        )
        
        # Structure de données interne (sera sauvegardée en JSON)
        self._data: Dict[str, Any] = {
            "script_name": script_name,      # Pour vérifier qu'on charge le bon checkpoint
            "started_at": None,              # Horodatage du début
            "last_saved_at": None,           # Horodatage de la dernière sauvegarde
            "current_step": "init",          # Étape en cours (hashing, classifying, etc.)
            "processed_files": [],           # Liste des fichiers déjà traités
            "results": {},                   # Résultats par fichier (hash, catégorie, etc.)
            "total_files": 0,                # Nombre total de fichiers à traiter
            "metadata": {}                   # Données personnalisées (flexible)
        }
        
        # Variables de contrôle
        self._last_save_time: float = 0    # Timestamp Unix de la dernière sauvegarde
        self._dirty: bool = False           # True = des changements non sauvegardés existent
        
        # Active les gestionnaires de sortie
        self._register_exit_handlers()
    
    def _register_exit_handlers(self):
        """
        Enregistre les fonctions à appeler en cas d'interruption.
        
        POURQUOI ?
        ----------
        Quand l'utilisateur fait Ctrl+C ou tue le processus, Python reçoit
        un "signal". Par défaut, le programme s'arrête immédiatement.
        On veut sauvegarder AVANT de s'arrêter.
        
        SIGNAUX INTERCEPTÉS :
        - SIGINT : Ctrl+C (interruption clavier)
        - SIGTERM : kill depuis un autre terminal
        - atexit : fermeture normale du programme
        """
        # atexit.register() enregistre une fonction qui sera appelée
        # automatiquement quand le programme Python se termine normalement
        atexit.register(self._emergency_save)
        
        # signal.signal() remplace le comportement par défaut d'un signal
        # SIGINT (2) = Ctrl+C envoyé par le terminal
        signal.signal(signal.SIGINT, self._signal_handler)
        
        # SIGTERM (15) = signal "terminer proprement" envoyé par kill
        signal.signal(signal.SIGTERM, self._signal_handler)
    
    def _signal_handler(self, signum, frame):
        """
        Appelé quand Ctrl+C ou kill est reçu.
        
        PARAMÈTRES (fournis automatiquement par Python) :
        - signum : numéro du signal (2 pour SIGINT, 15 pour SIGTERM)
        - frame : état de la pile d'exécution (non utilisé ici)
        
        COMPORTEMENT :
        1. Affiche un message d'avertissement
        2. Sauvegarde d'urgence
        3. Quitte le programme avec code 1 (erreur)
        """
        print(f"\n\n⚠️  Interruption détectée ! Sauvegarde du checkpoint...")
        self._emergency_save()
        print(f"✅ Checkpoint sauvegardé dans : {self.checkpoint_file}")
        print("   Vous pourrez reprendre en relançant le script.")
        exit(1)  # Code 1 = sortie avec erreur (pour les scripts shell)
    
    def _emergency_save(self):
        """
        Sauvegarde uniquement si nécessaire (données modifiées depuis dernier save).
        
        OPTIMISATION :
        On vérifie _dirty pour éviter une écriture disque inutile.
        On vérifie started_at car si on n'a jamais vraiment commencé,
        il n'y a rien à sauvegarder.
        """
        if self._dirty and self._data.get("started_at"):
            self._save_to_disk()
    
    def _save_to_disk(self):
        """
        Écrit les données actuelles dans le fichier JSON.
        
        FORMAT JSON :
        Le JSON est choisi car :
        - Lisible par un humain (on peut l'ouvrir avec un éditeur)
        - Portable (fonctionne sur tous les systèmes)
        - Facile à débugger
        
        GESTION D'ERREURS :
        Si l'écriture échoue (disque plein, permissions, etc.),
        on affiche une erreur mais on continue le traitement.
        """
        self._data["last_saved_at"] = datetime.now().isoformat()
        try:
            # Crée le dossier si nécessaire (ne fait rien s'il existe déjà)
            os.makedirs(self.checkpoint_dir, exist_ok=True)
            
            # 'w' = mode écriture (écrase le fichier existant)
            # encoding='utf-8' = gère les caractères accentués (français, etc.)
            with open(self.checkpoint_file, 'w', encoding='utf-8') as f:
                # indent=2 : JSON formaté, facile à lire
                # ensure_ascii=False : garde les caractères Unicode (é, à, etc.)
                json.dump(self._data, f, indent=2, ensure_ascii=False)
            
            self._dirty = False  # Les données sont maintenant à jour sur disque
            self._last_save_time = time.time()  # Timestamp Unix actuel
        except Exception as e:
            print(f"[ERREUR] Impossible de sauvegarder le checkpoint : {e}")
    
    def _maybe_autosave(self):
        """
        Vérifie si c'est le moment de sauvegarder automatiquement.
        
        LOGIQUE :
        - Si des données ont changé (_dirty=True)
        - ET si assez de temps s'est écoulé depuis la dernière sauvegarde
        → On sauvegarde
        
        Cette fonction est appelée après chaque update() pour vérifier.
        C'est plus efficace qu'un timer séparé (threads).
        """
        elapsed = time.time() - self._last_save_time
        if self._dirty and elapsed >= self.autosave_interval:
            self._save_to_disk()
    
    # =========================================================================
    # API PUBLIQUE - Fonctions destinées à être utilisées par d'autres scripts
    # =========================================================================
    
    def has_existing(self) -> bool:
        """
        Vérifie si un checkpoint existe et est valide.
        
        RETOURNE :
        - True : un checkpoint existe et correspond à ce script
        - False : pas de checkpoint ou checkpoint invalide/corrompu
        
        POURQUOI VÉRIFIER script_name ?
        Évite de charger un checkpoint créé par un autre script.
        """
        if not os.path.exists(self.checkpoint_file):
            return False
        
        try:
            with open(self.checkpoint_file, 'r', encoding='utf-8') as f:
                data = json.load(f)
                return data.get("script_name") == self.script_name
        except (json.JSONDecodeError, IOError):
            # Fichier corrompu ou illisible
            return False
    
    def load_existing(self) -> Optional[Dict]:
        """
        Charge les données d'un checkpoint existant.
        
        RETOURNE :
        - Les données du checkpoint (dict) si valide
        - None si le checkpoint n'existe pas ou est invalide
        
        EFFET DE BORD :
        Remplace self._data par les données chargées.
        """
        if not self.has_existing():
            return None
        
        try:
            with open(self.checkpoint_file, 'r', encoding='utf-8') as f:
                self._data = json.load(f)
                return self._data.copy()  # Retourne une copie (protection)
        except Exception:
            return None
    
    def prompt_resume(self) -> bool:
        """
        Affiche les infos du checkpoint et demande si on veut reprendre.
        
        INTERFACE UTILISATEUR :
        Affiche une boîte d'information avec :
        - Nombre de fichiers déjà traités
        - Total estimé de fichiers
        - Étape actuelle (hashing, classifying, etc.)
        - Date de la dernière sauvegarde
        
        RETOURNE :
        - True : l'utilisateur veut reprendre (a tapé 'o' ou 'oui')
        - False : l'utilisateur veut recommencer à zéro
        """
        data = self.load_existing()
        if not data:
            return False
        
        processed_count = len(data.get("processed_files", []))
        total = data.get("total_files", 0)
        last_saved = data.get("last_saved_at", "inconnu")
        step = data.get("current_step", "inconnu")
        
        # Affichage formaté pour une bonne lisibilité
        print(f"\n{'='*60}")
        print(f"📁 CHECKPOINT TROUVÉ !")
        print(f"{'='*60}")
        print(f"   Fichiers traités : {processed_count} / {total}")
        print(f"   Étape actuelle   : {step}")
        print(f"   Dernière sauvegarde : {last_saved}")
        print(f"{'='*60}")
        
        response = input("\nVoulez-vous reprendre ? (o/n) > ").strip().lower()
        return response in ['o', 'oui', 'y', 'yes']
    
    def reset(self):
        """
        Supprime le checkpoint existant et repart à zéro.
        
        UTILISÉ QUAND :
        - L'utilisateur choisit de ne pas reprendre
        - On veut forcer un nouveau traitement complet
        """
        if os.path.exists(self.checkpoint_file):
            os.remove(self.checkpoint_file)
        
        # Réinitialise la structure de données
        self._data = {
            "script_name": self.script_name,
            "started_at": None,
            "last_saved_at": None,
            "current_step": "init",
            "processed_files": [],
            "results": {},
            "total_files": 0,
            "metadata": {}
        }
        self._dirty = False
    
    def start(self, total_files: int, step: str = "processing"):
        """
        Démarre ou reprend le compteur de traitement.
        
        PARAMÈTRES :
        - total_files : nombre total de fichiers à traiter
        - step : nom de l'étape (pour l'affichage lors de la reprise)
        
        COMPORTEMENT :
        - Si started_at est vide → c'est un nouveau traitement
        - Sinon → on continue un traitement existant
        """
        if not self._data.get("started_at"):
            self._data["started_at"] = datetime.now().isoformat()
        
        self._data["total_files"] = total_files
        self._data["current_step"] = step
        self._dirty = True
        self._last_save_time = time.time()
        self._save_to_disk()  # Sauvegarde immédiate au démarrage
    
    def set_step(self, step: str):
        """
        Change l'étape actuelle (utilisé pour le suivi de progression).
        
        EXEMPLES D'ÉTAPES :
        - "hashing" : calcul des hash SHA-256
        - "classifying" : classification par l'IA
        - "moving" : déplacement des fichiers
        """
        self._data["current_step"] = step
        self._dirty = True
        self._save_to_disk()  # Sauvegarde immédiate lors d'un changement d'étape
    
    def update(self, filepath: str, result: Any = None):
        """
        Marque un fichier comme traité.
        
        PARAMÈTRES :
        - filepath : chemin complet du fichier traité
        - result : résultat optionnel (hash, catégorie, statut, etc.)
        
        COMPORTEMENT :
        1. Ajoute le fichier à la liste des fichiers traités
        2. Stocke le résultat si fourni
        3. Déclenche peut-être une sauvegarde automatique
        
        IMPORTANT :
        Cette fonction est appelée très fréquemment (après chaque fichier).
        Elle doit être rapide → la sauvegarde n'est pas systématique.
        """
        if filepath not in self._data["processed_files"]:
            self._data["processed_files"].append(filepath)
        
        if result is not None:
            self._data["results"][filepath] = result
        
        self._dirty = True
        self._maybe_autosave()  # Vérifie si on doit sauvegarder
    
    def get_remaining(self, all_files: List[str]) -> List[str]:
        """
        Calcule les fichiers qu'il reste à traiter.
        
        PARAMÈTRE :
        - all_files : liste complète des fichiers à traiter
        
        RETOURNE :
        - Liste des fichiers qui ne sont PAS dans processed_files
        
        UTILISATION TYPIQUE :
        remaining = checkpoint.get_remaining(all_files)
        for f in remaining:  # Ne traite que les fichiers restants
            ...
        """
        processed_set = set(self._data["processed_files"])  # Set = recherche O(1)
        return [f for f in all_files if f not in processed_set]
    
    def get_processed_set(self) -> Set[str]:
        """
        Retourne l'ensemble des fichiers déjà traités (optimisé pour la recherche).
        
        POURQUOI UN SET ?
        La structure Set permet de vérifier "if x in set" en temps constant O(1),
        alors qu'une liste nécessite de parcourir tous les éléments O(n).
        """
        return set(self._data["processed_files"])
    
    def get_results(self) -> Dict[str, Any]:
        """
        Retourne tous les résultats stockés.
        
        RETOURNE :
        Dictionnaire { chemin_fichier: résultat }
        
        Retourne une COPIE pour éviter les modifications accidentelles.
        """
        return self._data["results"].copy()
    
    def get_progress_percent(self) -> float:
        """
        Calcule le pourcentage de progression.
        
        FORMULE :
        (fichiers traités / total fichiers) × 100
        
        PROTECTION :
        Retourne 0 si total_files est 0 (évite division par zéro).
        """
        total = self._data.get("total_files", 0)
        if total == 0:
            return 0.0
        processed = len(self._data["processed_files"])
        return (processed / total) * 100
    
    def get_processed_count(self) -> int:
        """Retourne simplement le nombre de fichiers traités."""
        return len(self._data["processed_files"])
    
    def set_metadata(self, key: str, value: Any):
        """
        Stocke une métadonnée personnalisée.
        
        UTILISATION :
        Permet de stocker des données spécifiques au script.
        Par exemple : le lot actuel de l'API, la liste des fichiers pour l'IA, etc.
        
        EXEMPLE :
        checkpoint.set_metadata("current_batch", 5)
        checkpoint.set_metadata("ai_results", {"file.txt": "category"})
        """
        self._data["metadata"][key] = value
        self._dirty = True
    
    def get_metadata(self, key: str, default: Any = None) -> Any:
        """
        Récupère une métadonnée personnalisée.
        
        PARAMÈTRES :
        - key : clé de la métadonnée
        - default : valeur par défaut si la clé n'existe pas
        
        EXEMPLE :
        batch = checkpoint.get_metadata("current_batch", 0)
        """
        return self._data["metadata"].get(key, default)
    
    def save(self):
        """Force une sauvegarde immédiate (sans attendre l'autosave)."""
        self._dirty = True
        self._save_to_disk()
    
    def complete(self):
        """
        Marque le traitement comme terminé.
        
        COMPORTEMENT :
        1. Supprime le fichier checkpoint (plus besoin de reprendre)
        2. Désactive le handler atexit (évite une sauvegarde inutile)
        
        IMPORTANT :
        Toujours appeler cette fonction à la fin d'un traitement réussi !
        Sinon le prochain lancement proposera de "reprendre" un travail terminé.
        """
        print(f"\n✅ Traitement terminé ! Suppression du checkpoint...")
        if os.path.exists(self.checkpoint_file):
            os.remove(self.checkpoint_file)
        self._dirty = False
        atexit.unregister(self._emergency_save)
```

---

## Script organisateur.py

Script principal qui utilise le CheckpointManager pour organiser les fichiers.

### Structure générale

```
main()
  ├── Initialisation du checkpoint
  ├── Étape 1: find_duplicates() - Recherche de doublons via hash SHA-256
  ├── Étape 2: process_duplicates_and_suggest_deletions() - Traitement doublons
  └── Étape 3: classify_and_copy_files() - Classification IA via Gemini
```

### Fonctions principales annotées

```python
def calculate_hash(filepath, block_size=65536):
    """
    Calcule l'empreinte numérique unique d'un fichier.
    
    QU'EST-CE QU'UN HASH ?
    ----------------------
    C'est comme une "empreinte digitale" du fichier.
    Deux fichiers identiques → même hash
    Fichiers différents → hash différents (avec quasi-certitude)
    
    SHA-256 = algorithme de hachage cryptographique
    Produit une chaîne de 64 caractères hexadécimaux
    Exemple: "a3f2b9c8d1e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0"
    
    PARAMÈTRE block_size :
    On lit le fichier par blocs de 64 Ko au lieu de tout d'un coup.
    Raison : un fichier de 10 Go ne tiendrait pas en mémoire RAM !
    """
    sha256 = hashlib.sha256()  # Crée un objet "calculateur" de hash
    try:
        with open(filepath, 'rb') as f:  # 'rb' = read binary (octets bruts)
            while True:
                data = f.read(block_size)  # Lit 64 Ko
                if not data:               # Fin de fichier
                    break
                sha256.update(data)        # Ajoute ces octets au calcul
        return sha256.hexdigest()          # Retourne le hash final en hexadécimal
    except IOError:
        return None  # Fichier inaccessible


def find_duplicates(folder, checkpoint=None):
    """
    Parcourt un dossier et identifie les fichiers en double.
    
    ALGORITHME :
    1. Liste tous les fichiers (sauf dossiers exclus)
    2. Pour chaque fichier, calcule son hash SHA-256
    3. Regroupe les fichiers par hash
    4. Les groupes avec >1 fichier = doublons !
    
    STRUCTURE DE DONNÉES :
    hashes = {
        "abc123...": ["/path/file1.txt", "/path/copie_file1.txt"],  # Doublons!
        "def456...": ["/path/unique.pdf"]  # Unique
    }
    
    OPTIMISATION AVEC CHECKPOINT :
    Si on reprend, on charge les résultats déjà calculés et on ne traite
    que les fichiers restants.
    """
    # ... voir code complet dans le fichier
```

### Flux d'exécution détaillé

```
┌─────────────────────────────────────────────────────────────┐
│                         main()                               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  1. Demande le dossier à analyser                           │
│     input("Glisser-déposer le dossier...")                 │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  2. Initialise le CheckpointManager                         │
│     checkpoint = CheckpointManager(folder, "organisateur") │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  3. Vérifie si un checkpoint existe                         │
│     if checkpoint.has_existing():                          │
│         - Affiche les infos du checkpoint                   │
│         - Demande reprendre ou recommencer                  │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
         Reprendre                      Recommencer
              │                               │
              ▼                               ▼
┌─────────────────────┐          ┌─────────────────────┐
│ Charge l'état       │          │ checkpoint.reset()  │
│ précédent           │          │ Repart à zéro       │
└─────────────────────┘          └─────────────────────┘
              │                               │
              └───────────────┬───────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  4. ÉTAPE 1 - Recherche des doublons (si pas déjà fait)    │
│                                                             │
│  Pour chaque fichier:                                       │
│    1. Calcule le hash SHA-256                               │
│    2. checkpoint.update(filepath, hash)                     │
│    3. Affiche la progression                                │
│                                                             │
│  → Sauvegarde automatique toutes les 30 secondes           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  5. ÉTAPE 2 - Traitement des doublons                       │
│                                                             │
│  Pour chaque groupe de doublons:                            │
│    - Garde le fichier avec le meilleur nom                  │
│    - Liste les autres comme "à supprimer"                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  6. ÉTAPE 3 - Classification par IA                         │
│                                                             │
│  Pour chaque fichier:                                       │
│    1. Essaie de classer par mots-clés (rapide)             │
│    2. Sinon, demande à l'API Gemini (lent)                 │
│    3. checkpoint.update(filepath, category)                 │
│    4. Copie le fichier dans le bon dossier                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  7. Termine proprement                                       │
│     checkpoint.complete()                                   │
│     → Supprime le fichier checkpoint                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Améliorations Futures

### 🔴 Priorité Haute

1. **Barre de progression visuelle**

   ```python
   # Au lieu de: "Progression: 45.2%"
   # Afficher: "[████████████░░░░░░░░░░░░] 45.2% - 1523/3400 fichiers - ETA: 2h30m"
   
   # Utiliser la bibliothèque 'tqdm':
   # pip install tqdm
   from tqdm import tqdm
   for f in tqdm(remaining_files, desc="Hashing"):
       ...
   ```

2. **Mode "dry run" (simulation)**

   ```python
   # Permet de voir ce que le script FERAIT sans réellement modifier les fichiers
   # Ajouter un argument --dry-run
   if args.dry_run:
       print(f"[DRY RUN] Copierait {filepath} vers {category}")
   else:
       shutil.copy2(filepath, target_dir)
   ```

3. **Journalisation (logging)**

   ```python
   # Garder un historique des opérations dans un fichier log
   import logging
   logging.basicConfig(filename='organisateur.log', level=logging.INFO)
   logging.info(f"Fichier {filepath} classé dans {category}")
   ```

### 🟡 Priorité Moyenne

1. **Interface graphique (GUI)**
   - Utiliser Tkinter ou PyQt pour une interface visuelle
   - Drag & drop du dossier
   - Bouton pause/reprendre
   - Graphique de progression

2. **Configuration externe**

   ```python
   # Fichier config.yaml au lieu de catégories codées en dur
   # config.yaml:
   categories:
     "UQAM - DIC9345 - TALN":
       - dic9345
       - taln
       - "langage naturel"
   ```

3. **Tests unitaires automatisés**

   ```python
   # Fichier test_checkpoint_manager.py
   def test_save_and_load():
       cp = CheckpointManager("/tmp", "test")
       cp.start(100)
       cp.update("/path/file.txt", "result")
       cp.save()
       
       cp2 = CheckpointManager("/tmp", "test")
       assert cp2.has_existing()
       assert cp2.get_processed_count() == 1
   ```

### 🟢 Priorité Basse

1. **Traitement parallèle**

   ```python
   # Utiliser multiprocessing pour calculer plusieurs hash en parallèle
   from multiprocessing import Pool
   with Pool(4) as p:
       hashes = p.map(calculate_hash, file_list)
   ```

2. **Base de données SQLite**

   ```python
   # Remplacer JSON par SQLite pour les très gros volumes
   # Avantages: requêtes rapides, pas de chargement complet en RAM
   import sqlite3
   conn = sqlite3.connect('.checkpoint.db')
   ```

3. **API REST pour monitoring**

   ```python
   # Exposer la progression via une API web
   # Permet de surveiller depuis un navigateur ou une app mobile
   from flask import Flask
   app = Flask(__name__)
   
   @app.route('/status')
   def status():
       return {"progress": checkpoint.get_progress_percent()}
   ```

4. **Notifications**

    ```python
    # Envoyer une notification quand le traitement est terminé
    # macOS: osascript -e 'display notification "Terminé!"'
    # Ou par email/SMS via API
    ```

---

## Commandes Mémo

```bash
# Activer l'environnement (à faire à chaque nouveau terminal)
cd /Users/bk280625/documents041025/MonCode
source organizer_env/bin/activate

# Lancer le script
python3 organisateur.py

# Vérifier qu'un checkpoint existe
ls -la /chemin/du/dossier/.organisateur_checkpoint.json

# Supprimer manuellement un checkpoint (forcer recommencer)
rm /chemin/du/dossier/.organisateur_checkpoint.json

# Désactiver l'environnement virtuel
deactivate
```

---

> 🎂 **Joyeux Anniversaire encore une fois !** Cette documentation est mon cadeau pour toi - du code qui s'explique lui-même ! 🎉

> [!WARNING]
> **Clé API requise** : Ajoutez votre clé API Google AI Studio à la ligne 134 du fichier avant d'exécuter.

---

> **Demain** : Programme `classifierv1806.py` - Classification avec mémoire persistante
