Voici un prompt structuré selon ton modèle, conçu pour reproduire la démarche appliquée au dossier Amazon (nettoyage, décomposition, prévision/forecast et recomposition) en l'adaptant à ton projet sur le mot-clé **"Cadeau"** à partir des données de Google Trends.

---

### **PROMPT : Analyse, Nettoyage et Prévision des tendances Google Trends pour "Cadeau"**

#### **1. RÔLE**

Tu es un ingénieur en IA et data scientist expert en séries temporelles, spécialisé dans l'analyse de données de tendances de recherche (Google Trends) et le traitement de données macro-économiques ou saisonnières.

#### **2. CONTEXTE**

Je travaille sur un projet d'analyse de données (projet TSA) similaire à une étude réalisée précédemment sur le dossier Amazon. Je souhaite analyser l'évolution temporelle et la saisonnalité des recherches mondiales ou nationales pour le terme **"Cadeau"** en m'appuyant sur un fichier de données de séries temporelles issues de Google Trends (`time_series_Worldwide_20040101-0100_20261012-0816.csv`). L'objectif est de structurer le pipeline d'analyse complet : nettoyage, décomposition de la série, modélisation/prévision (*forecasting*) et recomposition des composantes.

#### **3. TÂCHE**

Rédige un script en Python (utilisant des bibliothèques telles que Pandas, Statsmodels ou Prophet) ou décris étape par étape la méthodologie technique permettant de :

1. **Nettoyer et formater** les données brutes du fichier CSV Google Trends pour la requête "Cadeau".
2. **Décomposer** la série temporelle en ses composantes principales (tendance, saisonnalité, résidus).
3. **Réaliser une prévision (*forecast*)** sur les périodes futures.
4. **Recomposer** la série finale à partir des prévisions des différentes composantes.

#### **4. CONTRAINTES**

* Utiliser rigoureusement la structure des fichiers d'exemple du projet (`Prompt_cleaning_&_decomposition.txt`, `Prompt_cleaning_&_Forcast_&_Recomposition.txt`, etc.).


* Assurer la gestion des valeurs manquantes ou aberrantes propres aux données Google Trends (pics de fin d'année/Noël très marqués pour le terme "Cadeau").
* Fournir un code propre, commenté et directement exécutable dans un notebook Jupyter.

#### **5. FORMAT DE SORTIE**

Un guide technique structuré sous forme de blocs de code Python documentés et accompagnés d'explications méthodologiques pour chaque étape (Nettoyage ➔ Décomposition ➔ Forecast ➔ Recomposition).

#### **6. EXEMPLES**

* **Bon** : `result = seasonal_decompose(df['cadeau'], model='additive', period=12)` pour l'étape de décomposition de la saisonnalité annuelle.
* **Mauvais** : Appliquer un modèle linéaire simple sans prendre en compte la forte saisonnalité des fêtes de fin d'année propre au mot "Cadeau".

#### **7. CRITÈRES DE RÉUSSITE**

* Le pipeline doit reproduire fidèlement la logique séquentielle des scripts d'analyse Amazon du projet.


* Le traitement particulier de la saisonnalité (crucial pour le terme "Cadeau") doit être explicitement pris en compte dans le modèle de prévision.

#### **8. GESTION DE L'AMBIGUÏTÉ**

Si une précision manque concernant la granularité temporelle exacte (hebdomadaire ou mensuelle) du fichier CSV ou l'horizon de prévision souhaité, fais l'hypothèse d'une granularité hebdomadaire sur plusieurs années et signale-le au début de ta réponse.