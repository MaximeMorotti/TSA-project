# 🎁 Prévoir l'intérêt pour le mot « Cadeau » sur Google

Projet de cours d'**analyse de séries temporelles** (TSA, *Time Series Analysis*).

On prend une vraie série de données, le nombre de recherches Google pour le mot **« Cadeau »** dans le monde depuis 2004, et on la traite de bout en bout : on la nettoie, on la décompose pour comprendre comment elle est construite, on prévoit les 12 mois suivants, puis on vérifie honnêtement si ces prévisions valent quelque chose.

> **Auteurs :** Maxime Morotti & Leopold Stiffel

![Intérêt mondial pour « Cadeau » sur Google, 2004-2026](images/serie_cadeau.png)

*Un pic chaque décembre, un niveau qui monte par vagues : toute l'histoire de la série tient dans ce graphique.*

---

## Pourquoi ce sujet ?

« Cadeau » est un cas d'école pour apprendre les séries temporelles :

- **une saisonnalité très marquée** : chaque année, les recherches explosent en novembre et décembre (Noël), avec un second pic plus petit en mai-juin (fête des mères) ;
- **une tendance de fond** : l'intérêt monte sur 20 ans, mais par vagues et pas en ligne droite ;
- **quelques accidents** qu'il faut repérer et corriger, comme l'effondrement de mars 2020 (confinement COVID).

C'est donc une série où les méthodes classiques ont quelque chose à trouver, et où on peut vérifier facilement si elles le trouvent.

## Les données

| | |
|---|---|
| **Source** | [Google Trends](https://trends.google.com/), mot-clé « Cadeau », monde entier |
| **Fichier** | `time_series_Worldwide_20040101-0100_20261012-0816.csv` |
| **Période** | janvier 2004 → septembre 2026 (273 mois) |
| **Valeur** | un indice de 0 à 100 (100 = le mois avec le plus de recherches) |

Attention : Google Trends ne donne pas un nombre de recherches. C'est un **indice relatif**, recalculé à chaque export.

---

## Ce qu'on a fait

Le projet se fait en deux temps : d'abord **à la main**, avec les méthodes vues en cours, puis avec un modèle automatique (**Prophet**), qu'on compare à la première approche.

### 1. L'analyse « manuelle » : `TSA-project.ipynb`

**Partie I : nettoyer et comprendre la série**
- Chargement et vérifications (valeurs manquantes, doublons, trous). On retire octobre 2026, qui n'était pas terminé au moment de l'export.
- Observation visuelle : tendance, saisonnalité, amplitude des pics.
- **Test du schéma** additif ou multiplicatif (méthode variance / niveau). Résultat : **multiplicatif**, parce que les pics de Noël grossissent avec le niveau général.
- **ANOVA à deux facteurs** (année × mois) pour confirmer statistiquement qu'il y a une tendance et une saisonnalité.
- Détection et correction des **valeurs aberrantes** (COVID, fête des mères tombée en juin…).

**Partie II : décomposer la série**

`Série = Tendance × Saisonnalité × Résidu`
- Tendance estimée par **moyenne mobile centrée d'ordre 12**.
- **12 coefficients saisonniers**, un par mois. Décembre vaut environ 2,5 fois un mois moyen.
- Tendance ajustée par une droite, puis analyse des résidus.

**Partie III : prévoir et recomposer**
- Prévision de chaque composante séparément, puis recombinaison.
- Prévision pour **octobre 2026 → septembre 2027**.
- **Backtest** : on cache la dernière année, on la prédit, et on compare avec la réalité.

### 2. Le modèle Prophet : `notebooks/prophet_cadeau.ipynb`

[Prophet](https://facebook.github.io/prophet/) est une bibliothèque de prévision créée par Meta. Le notebook suit une démarche en 15 étapes : modèles de référence simples, premier modèle, diagnostic des résidus, réglage de la saisonnalité et de la tendance, ajout d'événements (COVID, fête des mères), validation croisée dans le temps, puis comparaison finale sur la même année de test que l'analyse manuelle.

### 3. L'exemple Amazon : `Amazon-exemple/`

Avant de travailler sur « Cadeau », on a déroulé toute la méthode sur un exemple plus simple : le **chiffre d'affaires trimestriel d'Amazon** (2005-2020). Le dossier contient ce travail préparatoire, qui a servi de modèle pour le projet principal.

---

## Résultats clés

![Série observée, modèle ajusté et prévision sur 12 mois](images/prevision.png)

*En bleu la série réelle, en orange le modèle tendance × saisonnalité, en rouge la prévision pour oct. 2026 → sept. 2027.*

**Prévision manuelle** (indice Google Trends) :

| Oct 26 | Nov 26 | **Déc 26** | Jan 27 | Fév 27 | Mar 27 | Avr 27 | Mai 27 | Juin 27 | Juil 27 | Août 27 | Sep 27 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 35 | 62 | **104** | 31 | 37 | 29 | 30 | 41 | 40 | 29 | 28 | 31 |

**Qualité des prévisions** sur la dernière année, cachée aux modèles (MAPE = erreur moyenne en %) :

| Méthode | MAPE |
|---|---|
| Décomposition manuelle | 7,4 % |
| « Naïf saisonnier » (on répète l'an dernier) | 5,4 % |
| Prophet, meilleure version | **5,1 %** |

**Ce qu'on en retient**
- Prophet fait **nettement mieux que la méthode manuelle**.
- En revanche, il fait à peine mieux que la méthode la plus bête : « ce sera comme l'an dernier ». Il ne la bat clairement que sur la validation croisée (5,5 % contre 6,5 % d'erreur).
- La raison : la série est à 70 % de la saisonnalité, et son niveau ne bouge plus depuis 2021. Dans ce cas, l'année précédente est déjà une excellente prévision.
- On a choisi de **présenter ce résultat tel quel** plutôt que d'ajuster les modèles jusqu'à ce qu'ils « gagnent ». Savoir quand un modèle sophistiqué n'apporte rien fait aussi partie du métier.

---

## Contenu du dépôt

```
TSA-project/
├── TSA-project.ipynb              ← analyse manuelle (nettoyage, décomposition, prévision)
├── notebooks/
│   └── prophet_cadeau.ipynb       ← modélisation avec Prophet
├── time_series_Worldwide_...csv   ← données Google Trends
├── images/                      ← graphiques du README
├── classical-decomposition.html   ← fiche explicative de la décomposition classique
├── Prompt_starter.md              ← prompts utilisés avec l'IA (voir plus bas)
├── Prompt_prophet_cadeau.md
└── Amazon-exemple/                ← exemple d'entraînement sur le CA d'Amazon
    ├── amazon.xlsx
    ├── notebooks/
    └── Prompt_*.txt
```

## Lancer le projet

Il faut Python 3 et Jupyter.

```bash
pip install pandas numpy scipy statsmodels matplotlib prophet openpyxl jupyter
jupyter notebook
```

Ouvrez ensuite `TSA-project.ipynb`, puis `notebooks/prophet_cadeau.ipynb`, et lancez **Restart & Run All**.

## Outils

Python · pandas · NumPy · SciPy · statsmodels · Prophet · Matplotlib · Jupyter

## Utilisation de l'IA

Une partie du code a été écrite avec un assistant IA. Les fichiers `Prompt_*.md` / `Prompt_*.txt` contiennent les consignes qu'on lui a données. On les laisse dans le dépôt par transparence, et parce qu'ils montrent comment on a structuré le travail. Les choix de méthode, les vérifications et l'interprétation des résultats sont les nôtres.
