# NLP – Extractive Question Answering

## Présentation du projet

Ce projet consiste à développer un système de questions-réponses extractives en français capable d'identifier une réponse exacte dans un passage de texte ou de signaler l'absence de réponse.

Il s'inscrit dans le cadre du module de Traitement Automatique du Langage Naturel (TALN) en cinquième année du cycle ingénieur à l'EMSI Rabat.

## Objectifs

- Extraire automatiquement les réponses à partir d'un texte.
- Détecter les questions sans réponse.
- Comparer plusieurs approches NLP.
- Adapter les modèles à un domaine spécialisé.
- Calibrer la confiance des prédictions.
- Analyser les performances et les erreurs des modèles.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Développement |
| PyTorch | Entraînement des modèles |
| Hugging Face Transformers | Modèles préentraînés |
| CamemBERT | Questions-réponses en français |
| DistilBERT multilingue | Comparaison des performances |
| Scikit-learn | Évaluation et calibration |
| Pandas / NumPy | Traitement des données |
| Matplotlib | Visualisation des résultats |
| Jupyter Notebook | Expérimentation |

## Données

Le projet exploite le dataset francophone PIAF, complété par un corpus spécialisé issu de supports de cours TALN et des questions avec et sans réponse.

## Méthodologie

1. Collecte et préparation des données.
2. Prétraitement et tokenisation.
3. Implémentation d'une référence lexicale.
4. Fine-tuning de CamemBERT et DistilBERT.
5. Apprentissage du seuil d'abstention.
6. Adaptation au domaine spécialisé.
7. Calibration de la confiance.
8. Évaluation comparative et analyse des erreurs.

## Évaluation

Les performances sont étudiées à travers les métriques suivantes :

- Exact Match (EM).
- F1-score.
- Expected Calibration Error (ECE).
- Brier Score.
- Analyse par type de question.
- Étude d'ablation.

Les expériences permettent notamment d'étudier les difficultés liées à l'extraction des réponses et au compromis entre réponse correcte et abstention.

## Exécution du projet

Cloner le dépôt :

```bash
git clone https://github.com/Khouloudnajati/NLP-Extractive-Question-Answering.git
cd NLP-Extractive-Question-Answering/sujet7
```

Ouvrir le notebook Jupyter, installer les dépendances nécessaires et exécuter les cellules dans l'ordre.

## Livrables

- Notebook Jupyter avec résultats d'exécution.
- Article scientifique.
- Jeux de données et annotations.
- Résultats des expérimentations.

## Compétences mobilisées

Natural Language Processing · Deep Learning · Transformers · Transfer Learning · Fine-tuning · Model Evaluation · Confidence Calibration · Data Preprocessing

## Auteurs

- Najati Khouloud
- Yasmine Ayat

**Formation :** Cycle ingénieur – Intelligence Artificielle & Science des Données

**Établissement :** EMSI Rabat

**Année universitaire :** 2026–2027
