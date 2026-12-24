# Système de détection d'intrusions (IDS) par Machine Learning

## Présentation
Ce projet conçoit et évalue un IDS multi-classes sur le jeu de données CIC-IDS2017. Il distingue le trafic normal (BENIGN) de plusieurs familles d'attaques.

## Jeu de données
- **Dataset :** CIC-IDS2017 (Canadian Institute for Cybersecurity)
- **Problème :** classification à 13 classes
- **Volume :** 2 830 743 flux bruts, 2 498 105 après nettoyage

## Méthodologie
- Exploration des données
- Nettoyage et suppression des doublons
- Gestion du déséquilibre (plafonnement et poids de classes)
- Sélection de 20 variables
- Comparaison des modèles avec validation croisée à 5 plis
- Analyse des faux positifs et réglage du seuil d'alerte

## Algorithmes comparés

| Modèle | F1 macro (validation croisée) |
|---|---|
| Random Forest | 0,951 |
| Arbre de décision | 0,938 |
| Régression logistique | 0,810 |
| SVM linéaire | 0,712 |

## Résultats du modèle final (Random Forest lissé)

| Découpage | Détection | Fausses alertes |
|---|---|---|
| Aléatoire | 97,8 % | 0,10 % |
| Chronologique | 83,7 % | 0,27 % |

## Limites
- Un seul jeu de données, issu d'un réseau de laboratoire
- Modèle lissé conçu après observation des résultats de test
- Attaques web et bots moins bien détectés
- Détection d'attaques inconnues non évaluée

## Contenu du dépôt
- `IDS_v2.ipynb` : notebook contenant le code et les résultats
- `Rapport_IDS_FINAL.pdf` : rapport final du projet
- `results/` : fichiers CSV et métadonnées JSON des résultats expérimentaux

## Exécution
1. Télécharger les fichiers CSV de CIC-IDS2017 et les placer dans un dossier `dataset/`.
2. Installer les bibliothèques nécessaires :

   `pip install numpy pandas scikit-learn matplotlib seaborn joblib jupyter`

3. Ouvrir `IDS_v2.ipynb`, puis lancer *Kernel > Restart & Run All*.

## Réalisé par
- Asma Talbi
- Yasmine Yahia

**Encadrante :** Mme Cherifi

## Informations académiques
- **Module :** AASR
- **Université :** Abderrahmane Mira, Béjaïa
- **Année universitaire :** 2026-2027
- **Sujet 1 :** Système de détection d'intrusions
