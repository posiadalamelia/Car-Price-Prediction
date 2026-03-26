# Car Price Prediction

Projekt dotyczący predykcji cen samochodów z wykorzystaniem metod uczenia maszynowego w Pythonie (Jupyter Notebook / Google Colab).

## Opis projektu

Stworzono modele regresyjnych przewidujące cenę samochodu na podstawie dostępnych cech (np. marka, rok produkcji, przebieg, parametry techniczne).

Projekt obejmuje:
- analizę danych (EDA),
- przygotowanie i czyszczenie danych,
- selekcję cech,
- trenowanie modeli,
- ocenę i porównanie wyników.

## Zbiór danych

Wykorzystano dataset *Car Price Prediction*, zawierający informacje o samochodach, takie jak:
- marka i model,
- rok produkcji,
- przebieg,
- typ paliwa,
- parametry silnika,
- cena (zmienna docelowa).

## Wykorzystane technologie

- Python
- Jupyter Notebook / Google Colab

Biblioteki:
- pandas
- numpy
- matplotlib
- scikit-learn

## Modele uczenia maszynowego

W projekcie wykorzystano i porównano następujące modele:

### MLPRegressor
Sieć neuronowa zdolna do modelowania złożonych, nieliniowych zależności.

### RandomForestRegressor
Model zespołowy oparty na wielu drzewach decyzyjnych, odporny na przeuczenie i skuteczny dla danych tablicowych.

### SVR (Support Vector Regression)
Model wykorzystujący funkcje jądra, szczególnie skuteczny przy mniejszych zbiorach danych.

---

## Etapy projektu

1. Wczytanie danych  
2. Eksploracyjna analiza danych (EDA)  
   - wizualizacja rozkładów  
   - analiza zależności  
3. Czyszczenie danych  
   - obsługa brakujących wartości  
   - kodowanie zmiennych kategorycznych  
4. Selekcja cech  
   - VarianceThreshold  
   - SelectKBest  
5. Podział danych na zbiory treningowy i testowy  
6. Trenowanie modeli  
7. Ewaluacja i porównanie wyników  


## Metryki oceny

Modele oceniano przy użyciu następujących metryk:
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² (współczynnik determinacji)


## Wyniki

- RandomForestRegressor wykazał największą stabilność wyników  
- MLPRegressor osiągał dobre rezultaty po odpowiednim dostrojeniu  
- SVR był wrażliwy na dobór hiperparametrów  
