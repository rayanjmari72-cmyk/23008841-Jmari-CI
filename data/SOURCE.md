# Données du projet CI03 — source, licence, date

| Fichier | Série de la Banque mondiale | Code | Page officielle |
|---|---|---|---|
| `CI03_exportations_pct_pib.csv` | Exports of goods and services (% of GDP) | `NE.EXP.GNFS.ZS` | https://data.worldbank.org/indicator/NE.EXP.GNFS.ZS |
| `CI03_importations_pct_pib.csv` | Imports of goods and services (% of GDP) | `NE.IMP.GNFS.ZS` | https://data.worldbank.org/indicator/NE.IMP.GNFS.ZS |

- **Organisme :** Banque mondiale, *World Development Indicators*.
- **Copie utilisée :** dépôt public DataHub https://github.com/datasets/world-development-indicators, fichiers `indicators/ne.exp.gnfs.zs/data.csv` et `indicators/ne.imp.gnfs.zs/data.csv`, version du 01/07/2026 (« Automated data update », commit `4ebec5a2273f531ba238a34dbe440394dc5a6c4b`). Les fichiers sont copiés tels quels et seulement renommés.
- **Date d'extraction :** 19/11/2026.
- **Licence :** CC BY 4.0 (https://datacatalog.worldbank.org/public-licenses#cc-by). Redistribution autorisée avec mention de la source.
- **Format :** CSV, une ligne par pays et par année. Colonnes : `Country Name`, `Country Code`, `Year`, `Value` (% du PIB).
- **Contenu :** années 1960 à 2025 ; pays et regroupements de pays (régions, niveaux de revenu, monde).

## Mettre à jour depuis le site officiel
Sur chacune des deux pages officielles, bouton **Download > CSV**. Dans l'archive, prendre le fichier dont le nom commence par `API_` et le déposer ici sous le nom indiqué dans le tableau. La fonction `charger_serie` du notebook reconnaît ce format (4 lignes d'en-tête, une colonne par année). Les chiffres peuvent alors différer légèrement de ceux du rapport, la Banque mondiale révisant ses séries.

## Remarque
Le solde commercial n'est pas téléchargé : il est calculé dans le notebook (exportations − importations), ce qui correspond à la définition de la série `NE.RSB.GNFS.ZS` de la Banque mondiale.
