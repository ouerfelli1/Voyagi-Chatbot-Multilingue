# Voyagi — Agent Conversationnel Multilingue pour Agence de Voyage
**Mini Projet Data Science · Polytech INTL · Département IRM (3e année, 2026-2027)**

## Description
Assistant conversationnel multilingue (Français, Anglais, Arabe standard, Dialecte tunisien en graphie arabe et latine/arabizi) développé selon la méthodologie **CRISP-DM**.

## Architecture du pipeline
1. **Module 1 (Détection de langue/dialecte)** : TF-IDF n-grammes de caractères + Régression Logistique (100% Accuracy).
2. **Module 2 (Filtre Voyage / Hors-voyage)** : One-Class SVM sur embeddings multilingues (`paraphrase-multilingual-MiniLM-L12-v2`).
3. **Module 3 (Classification d'intention - 6 catégories / 18 sous-catégories)** : Benchmark entre un **1D-CNN entraîné from scratch (PyTorch)** et **MiniLM + LogReg**.
4. **Module 4 (Extraction d'entités NER)** : Extraction de lieux (`<LOC>`) et dates (`<DATE>`).
5. **Module 5 (API externes)** : Météo en direct (Open-Meteo) et taux de change EUR/TND en direct (ExchangeRate-API).
6. **Module 6 (Interface)** : Application web interactive **Gradio** avec retour utilisateur (`👍 J'aime` / `👎 Je n'aime pas`).

## Installation et exécution
```bash
pip install -r requirements.txt
```
Exécuter le notebook `Voyagi_Pipeline_Complet.ipynb` dans l'ordre des cellules pour générer le corpus, entraîner les modèles et lancer l'interface Gradio.
