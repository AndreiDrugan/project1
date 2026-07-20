# Predicția Scorului de Performanță Relativă a Școlilor

O soluție de clasificare bazată pe CatBoost pentru a prezice calificativul `Relative Performance Rating` al instituțiilor de învățământ din Austin, Texas. Proiectul se concentrează pe corelarea datelor demografice ale elevilor și a ratingurilor parțiale cu performanța generală a campusurilor.

Datele brute provin din portalul oficial City of Austin (data.austintexas.gov).

## Structura proiectului

- `main.ipynb` — Notebook-ul cu preprocesarea datelor (Label Encoding pentru categorii) și pipeline-ul de antrenare.
- `.gitignore` — Configurat pentru a omite fișierele mari de date (`train.csv`, `test.csv`) și output-ul final (`submission.csv`).

## Abordare Tehnică

1. **Preprocesare:** Variabilele de tip text (precum `County`, `School Type`, `Charter` sau ratingurile exprimate prin litere) sunt transformate în valori numerice folosind `LabelEncoder` din scikit-learn.
2. **Modelare:** Am folosit `CatBoostClassifier` direct pe setul de date procesat. Modelul se descurcă excelent cu acest tip de date tabulare fără a necesita o normalizare complexă a caracteristicilor numerice (ex. `Number of Students`).
3. **Output:** Predicțiile finale sunt mapate înapoi pe ID-urile din setul de test și exportate în formatul cerut (`submission.csv`).

## Cum se rulează

1. Clonează repository-ul.
2. Pune fișierele `train.csv` și `test.csv` în folderul principal.
3. Instalează pachetele necesare:
   ```bash
   pip install pandas numpy scikit-learn catboost
   ```
