# Script de la vidéo de démonstration (60 à 90 secondes)

À enregistrer soi-même : capture d'écran du notebook avec la voix, en français, format MP4, 720p minimum.
Fichier attendu : `video/demonstration.mp4` (ou un lien de lecture dans le `README.md`). Ne montrer ni mot de passe ni jeton.

| Temps | À l'écran | À dire |
|---|---|---|
| 0–20 s | En-tête du notebook, puis section 1 | « Bonjour, je suis [NOM PRÉNOM], groupe [GROUPE]. Mon sujet est le CI03 : prévoir la balance commerciale. Le solde commercial, ce sont les exportations moins les importations. Ma question : peut-on prévoir le solde d'un pays pour l'année suivante mieux qu'en reprenant simplement le dernier chiffre connu ? » |
| 20–45 s | Section 2 (tableau des variables), puis figure 4 | « J'utilise deux séries de la Banque mondiale, exportations et importations en pourcentage du PIB, pour 193 pays de 1990 à 2025. L'algorithme est une régression Ridge : elle prévoit le solde à partir des quatre dernières années du pays. J'apprends sur 1995 à 2015, je règle le modèle sur 2016 à 2020, et je teste une seule fois sur 2021 à 2025. » |
| 45–75 s | Tableau des résultats et figure 6 | « Sur le test, la persistance se trompe en moyenne de 3,82 points de PIB, et Ridge de 3,79. Le gain est de 0,8 % seulement, alors que je visais 5 %. La forêt aléatoire fait moins bien, avec 3,94. Le solde bouge peu d'une année à l'autre : le dernier chiffre connu contient presque toute l'information. » |
| 75–90 s | Section 9 (conclusion) | « À retenir : pour un pays stable comme le Maroc, l'erreur est d'environ 2 points de PIB. La limite principale : le modèle ne connaît que le passé du solde, il ne peut pas prévoir un choc comme en 2022. » |
