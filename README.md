# CI03 — Prévision de la balance commerciale

**Étudiant :** [NOM PRÉNOM] · **Code Apogée :** [CODE] · **Groupe :** [GROUPE]
ENCG Settat · S7 Commerce international · Module BD & DS · 2026–2027 · Enseignant : A. Larhlimi
Contrôle continu, partie B : Machine Learning appliqué au commerce international.

## Question
Connaissant le solde commercial d'un pays (exportations − importations de biens et services, en % du PIB) jusqu'à l'année *t*, peut-on prévoir son solde de l'année *t+1* mieux qu'en reconduisant la valeur de l'année *t* ?

## Données
Banque mondiale, *World Development Indicators* : exportations et importations de biens et services en % du PIB (`NE.EXP.GNFS.ZS`, `NE.IMP.GNFS.ZS`), licence CC BY 4.0, extraites le 19/11/2026.
Après nettoyage : 193 pays, 1990–2025, 6 113 lignes pays–année. Détails : `data/raw/SOURCE.md`.

## Méthode
- **Algorithme principal :** régression Ridge sur les soldes des années passées du pays.
- **Référence naïve :** persistance (solde de l'an prochain = solde de cette année). **Alternative :** forêt aléatoire.
- **Découpage chronologique :** entraînement 1995–2015 (3 398 lignes), validation 2016–2020 (892), test 2021–2025 (847).
- **Réglages choisis sur la validation :** 4 années passées, alpha = 0,01. Le test n'est utilisé qu'une fois.

## Résultats (MAE en points de PIB)
| Méthode | MAE validation | MAE test | RMSE test | R² test |
|---|---:|---:|---:|---:|
| Persistance (référence) | 3,27 | 3,82 | 6,36 | 0,886 |
| Moyenne passée du pays | 6,72 | 6,67 | 10,94 | 0,663 |
| **Ridge** | **3,19** | **3,79** | **6,26** | **0,890** |
| Forêt aléatoire | 3,25 | 3,94 | 6,51 | 0,881 |

Ridge fait 0,8 % de mieux que la persistance sur le test. L'objectif annoncé (au moins 5 %) n'est pas atteint : à l'horizon d'un an, le dernier solde connu reste presque la meilleure prévision.

## Contenu du dépôt
```
README.md                      ce fichier
requirements.txt               bibliothèques et versions
DECLARATION_IA.md              usage des outils d'IA
data/raw/                      deux fichiers CSV de la Banque mondiale + SOURCE.md
docs/fiche_CI03.md             fiche du sujet, extraction retenue, références
notebooks/projet_CI03.ipynb    notebook exécuté : code, résultats et compte rendu
figures/                       sept figures PNG produites par le notebook
rapport/rapport.pdf            export PDF du notebook
presentation/                  presentation.pdf et presentation.pptx (6 diapositives)
video/                         demonstration.mp4 (à déposer) et script de la vidéo
```

## Exécution
1. Python 3.12 puis `pip install -r requirements.txt` (inutile sur Google Colab, où ces bibliothèques sont déjà installées).
2. Ouvrir `notebooks/projet_CI03.ipynb` avec Jupyter et exécuter toutes les cellules dans l'ordre. Sur Google Colab, importer aussi le dossier `data/` à côté du notebook.
3. Les chemins sont relatifs, la graine aléatoire est fixée à 42 et aucune clé d'API n'est nécessaire. Les figures sont réécrites dans `figures/`.

## Vidéo
`video/demonstration.mp4` — ou lien de lecture : [LIEN À AJOUTER]

## Déclaration d'IA
Voir `DECLARATION_IA.md`.
