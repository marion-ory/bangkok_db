
# 🇹🇭 Bangkok Airbnb Investment Analysis 

## Le Projet

Investir dans l'immobilier locatif à Bangkok ne s'improvise pas. Face à un marché extrêmement dynamique mais polarisé, l'objectif de cette étude était de dépasser les idées reçues et les métriques de surface (comme les moyennes de prix globales) pour identifier les **vraies tendances macro et micro-économiques**.

Ce projet combine l'analyse statistique rigoureuse sous **Pandas**, la modélisation graphique des distributions avec **Seaborn**, et une approche de Business Intelligence géographique grâce à **Folium**.

---

## 🔍 Principaux Insights & Choix Analyste

### 1. Le Piège de la Moyenne vs. La Puissance de la Médiane
* **Moyenne globale :** `84.68 €` / nuit
* **Médiane globale :** `37.61 €` / nuit

**Analyse d'expert :** La moyenne est plus de **deux fois supérieure** à la médiane. Notre analyse par *Boxplot* a révélé une immense traînée d'outliers (jusqu'à plus de 30 000 Bahts / nuit). Quelques palais et penthouses de luxe saturent et faussent les statistiques globales. Pour sécuriser les business plans du fonds, **tous nos calculs de rentabilité se basent exclusivement sur la médiane**.

### 2. Typologie de Biens : *Room Type* vs *Quartier*
Plutôt que de lier le type de chambre uniquement au prix, nous avons croisé la distribution des `room_type` directement avec les zones géographiques :
* **Top Quartiers Premium (ex: Nong Chok, Parthum Wan, Vadhana) :** Forte concentration de `"Entire home/apt"`. Marché liquide, idéal pour de la cible touristique et expatriée à haute contribution.
* **Top Quartiers "Value" / Moins Chers (ex: Nong Khaem, Wang Thong Lang) :** Analyse cruciale pour le coût d'entrée (ticket d'entrée bas). Le graphique empilé (*Stacked Bar Chart*) permet de vérifier si ces bas prix cachent une majorité de `"Private rooms"` (colocation/chambre chez l'habitant) ou s'il s'agit de vrais appartements entiers sous-évalués.

---

## Cartographie Interactive (Geospatial BI)

Afin de rendre les résultats actionnables par les équipes d'acquisition, nous avons croisé le dataset Airbnb avec les contours officiels des districts de Bangkok (`Bangkok-districts.geojson`).

* **Technologie :** `Folium` (Choropleth map) avec intégration de couches `CartoDB positron`.
* **Interaction :** Ajout d'un `GeoJsonTooltip` injecté dynamiquement pour afficher le nom anglais du district (`dname_e`) instantanément au survol de la souris.
* **Livrable :** Un fichier autonome `carte_bangkok.html` visualisable sur n'importe quel navigateur, cartographiant le marché du jaune (accessible) au rouge foncé (premium).

---

## Structure du Code & Pipeline

Le notebook `databgk.ipynb` est découpé de manière séquentielle et reproductible :

1. **Data Cleaning & Typage :** Conversion et sécurisation de la colonne `price` en `float` numérique avec gestion des anomalies (`errors="coerce"`).
2. **Feature Engineering :** Conversion dynamique en Euros sur la base d'un taux de change fixe à `38 THB/EUR` avec création de la feature propre `price €`.
3. **Exploratory Data Analysis (EDA) :**
   * Segmentation descriptive des prix par quartier (`groupby`).
   * Analyse de distribution et détection d'outliers via *Seaborn Boxplot* (avec zoom restrictif sur la fourchette `0 - 200€` pour éliminer le bruit).
4. **Interactive Dashboarding :** Compilation de la carte choroplèthe interactive et export HTML.

---

## Installation & Utilisation

### Prérequis
Assurez-vous d'avoir Python 3.13 (ou version ultérieure) installé ainsi qu'un environnement virtuel configuré.

bash
# Cloner le dépôt
git clone [https://github.com/votre-username/bangkok-airbnb-investment.git](https://github.com/votre-username/bangkok-airbnb-investment.git)
cd bangkok-airbnb-investment

# Activer l'environnement virtuel (.venv)
source .venv/bin/activate  # Sur Mac/Linux
# .venv\Scripts\activate  # Sur Windows

# Installer les dépendances indispensables
pip install pandas seaborn matplotlib folium
