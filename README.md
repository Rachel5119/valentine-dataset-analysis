# Valentine Date Prediction — Analyse statistique et modélisation prédictive

Projet académique réalisé en 2ème année de cycle ingénieur **(Mathématiques Appliquées et Informatique) à Polytech Sorbonne** (avril 2026)

**Auteurs :** Chanez Merakeb, Lucien Coudert

## Objectif

Déterminer quelles caractéristiques individuelles influencent l'obtention d'un rendez-vous pour la Saint-Valentin, puis construire un modèle de classification capable de le prédire.

## Jeu de données

[Valentine Dataset (Kaggle)](https://www.kaggle.com/datasets/anyasorc/valentine-dataset) : **20 000 observations synthétiques**, 9 variables mixtes.

| Type | Variables |
|---|---|
| Quantitatives | Age, Income, Appearance_Score, Interests_Score, Confidence_Score |
| Qualitatives | Gender, Educational_Status, Job_Type |
| Cible (binaire) | Valentine_Date (1 = rendez-vous obtenu) |

## Démarche

1. **Prétraitement** : import, typage des variables qualitatives, contrôle des valeurs manquantes
2. **Réduction de dimension** : ACP (variables quantitatives), ACM (qualitatives), FAMD (mixtes)
3. **Clustering** : CAH, K-means, HCPC, comparaison et fiabilité des partitions
4. **Classification supervisée** (train/test 80/20, évaluation par accuracy et AUC) :
   LDA, QDA, AFD, CART, Random Forest, AdaBoost, régression logistique, LASSO, réseau de neurones

## Résultats clés

- L'inertie est répartie de façon **très homogène** entre les axes (environ 20 % chacun en ACP) : aucune structure dominante.
- Les clusters se superposent fortement, et la cible est répartie uniformément entre les groupes.
- Tous les modèles plafonnent à **environ 50 % d'accuracy et une AUC proche de 0,5**, réseau de neurones compris.

**Conclusion :** les variables disponibles ne contiennent pas d'information exploitable pour prédire la cible. Ce résultat est cohérent avec la nature synthétique des données. Le projet montre qu'il faut savoir **diagnostiquer l'absence de signal** plutôt que de forcer un modèle.

## Outils

- **R** (ACP/ACM/FAMD, clustering, modèles classiques) : FactoMineR, MASS (LDA/QDA), rpart, randomForest, gbm (AdaBoost), glmnet (LASSO), pROC (AUC)
- **Python** (réseau de neurones) : pandas, NumPy, scikit-learn (prétraitement), TensorFlow/Keras
