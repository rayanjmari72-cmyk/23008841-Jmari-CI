# Fiche du sujet CI03 — Prévision de la balance commerciale

| Élément | Contenu |
|---|---|
| Sujet | CI03 — Prévision de la balance commerciale |
| Catégorie | A. Régression et prévision |
| Question du catalogue | Prédire le solde commercial par pays |
| Modèles conseillés | Ridge, Random Forest |
| Sources conseillées | S5 (Banque mondiale, indicateurs du commerce), S9 (Office des Changes) |
| Enseignant | A. Larhlimi — ENCG Settat, S7 Commerce international, module BD & DS, 2026–2027 |

## Extraction retenue
- **Source :** S5, Banque mondiale, *World Development Indicators* (https://data.worldbank.org/topic/trade). La source S9 n'est pas utilisée.
- **Séries :** exportations et importations de biens et services en % du PIB (`NE.EXP.GNFS.ZS`, `NE.IMP.GNFS.ZS`).
- **Pays :** tous les pays disponibles, regroupements exclus (193 pays). **Partenaire :** reste du monde.
- **Période et fréquence :** 1990–2025, annuelle. **Unité :** % du PIB, pas de devise. **Code SH :** aucun (totaux tous produits).
- **Variable étudiée :** solde = exportations − importations, en points de PIB.

## Question traitée
Connaissant le solde commercial d'un pays jusqu'à l'année *t*, peut-on prévoir son solde de l'année *t+1* mieux qu'en reconduisant la valeur de l'année *t* ?

## Choix de méthode
- **Algorithme principal :** régression Ridge (n° [À REPORTER depuis la liste des 29 algorithmes du cours]).
- **Référence naïve :** persistance. **Alternative comparée :** forêt aléatoire.
- **Découpage :** chronologique (entraînement 1995–2015, validation 2016–2020, test 2021–2025).
- **Métrique principale :** MAE en points de PIB ; secondaires : RMSE et R².

## Références
- Banque mondiale, *World Development Indicators*, licence CC BY 4.0 : https://datacatalog.worldbank.org/public-licenses#cc-by
- Hoerl, A. E. et Kennard, R. W. (1970). *Ridge Regression: Biased Estimation for Nonorthogonal Problems*. Technometrics, 12(1), 55–67.
- Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.
- Documentation scikit-learn, `Ridge` : https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html
