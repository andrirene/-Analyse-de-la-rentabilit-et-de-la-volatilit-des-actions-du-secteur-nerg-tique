# Analyse de la rentabilité et de la volatilité des actions du secteur énergétique

Ce projet propose une analyse économétrique de la rentabilité et de la volatilité
des actions de deux grandes entreprises du secteur pétrolier :
**TotalEnergies** et **ExxonMobil**.

L’objectif est d’étudier la dynamique des rendements financiers,
leur volatilité conditionnelle et les interdépendances entre les deux titres,
dans un contexte de forte instabilité des marchés énergétiques.

## Problématique
Comment modéliser la volatilité et la rentabilité des actions pétrolières,
et dans quelle mesure ces dynamiques sont-elles interdépendantes ?

## Données
Les données utilisées sont des séries temporelles de prix boursiers
quotidiens de TotalEnergies et d’ExxonMobil, comprenant 2 492 observations.

Les rendements sont calculés à partir des prix et présentent :
- une stationnarité autour de zéro
- une forte volatilité conditionnelle
- une non-normalité des distributions

## Méthodologie
### Analyse descriptive
- Étude de l’évolution des prix dans le temps
- Analyse de la rentabilité des actions
- Tests de normalité et corrélogrammes

### Modèles univariés
- Modèles ARIMA-ARCH et AR-GARCH
- Modèles ARCH-in-Mean
- Prévisions de court terme de la rentabilité

### Modèles multivariés
- Modèle CCC-GARCH (corrélation constante)
- Modèle DCC-GARCH (corrélation dynamique)
- Test de validité CCC vs DCC

## Résultats principaux
- Les rendements des deux actions sont stationnaires mais fortement volatils.
- La volatilité conditionnelle est persistante, justifiant l’usage de modèles GARCH.
- Les actions TotalEnergies et ExxonMobil présentent une corrélation positive significative.
- Le modèle DCC-GARCH est plus pertinent que le modèle CCC, indiquant
  une corrélation évolutive dans le temps.
- ExxonMobil présente une volatilité plus élevée et plus instable que TotalEnergies.

## Contenu du dépôt
- `/report/` : rapport  complet
- `/data/` : description des données utilisées
- `/scripts/` : scripts d’estimation économétrique

## Auteure
ANDE Irene  

Master 1 – Ingénierie de Données & Evaluation Econométrique
Université d’Angers (2024–2025)
