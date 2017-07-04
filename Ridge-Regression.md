# Ridge Regression

Es wurden für folgende scikit-learn Bibliotheken für die Ridge Regression Implementierung verwendet:

* [KernelRidge](http://scikit-learn.org/stable/modules/generated/sklearn.kernel_ridge.KernelRidge.html#sklearn.kernel_ridge.KernelRidge)
* [RidgeClassifier](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.RidgeClassifier.html#sklearn.linear_model.RidgeClassifier)
* [RidgeClassifierCV](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.RidgeClassifierCV.html#sklearn.linear_model.RidgeClassifierCV)

# Ergebnisse
## RidgeClassifier
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.235040    | 0.152526 | 0.344202  | 0.310045 |
| 5000     | 0.225143    | 0.145000 | 0.324368  | 0.306227 |

## RidgeClassifierCV 

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.227515    | 0.153039 | 0.326880  | 0.298640 |
| 2000     | 0.220596    | 0.148589 | 0.314031  | 0.293105 |
| 5000     | 0.214322    | 0.142576 | 0.304506  | 0.288908 |
| 20000    | 0.206788    | 0.137071 | 0.291967 | 0.282054 |

### Mit Normalisierung
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.227132    | 0.153039 | 0.325901  | 0.298231 |

### Classifier mit normalize=True
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.252077    | 0.196970 | 0.338568  | 0.304108 |

### Verschiedene alpha Werte

| # Tweets | alphas   | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|----------|-------------|----------|-----------|----------|
| 2000     | (0.1, 0.3, 0.5, 0.7, 0.9)   | 0.230990    | 0.148907 | 0.335110  | 0.310830 |
| 2000     | (1.5, 1.7, 2.0, 2.2, 2.5)    | 0.223876    | 0.146917 | 0.322038  | 0.300244 |
| 2000     | (2.7, 3.0, 3.5, 3.7, 4.0)   | 0.221757    | 0.146641 | 0.317783  | 0.296962 |
| 2000     | (4.3, 4.5, 4.7, 5.0)  | 0.221056   | 0.147024 | 0.316168  | 0.295263 |
| 2000     | (5.0, 5.3, 5.5, 5.7, 6.0) | 0.220642   | 0.147199 | 0.315285  | 0.294257 |
| 2000     | (6.0, 7.0, 8.0, 9.0, 10.0) | 0.220359   | 0.148025 | 0.314031  | 0.293105 |
| 5000     | (2.7, 3.0, 3.5, 3.7, 4.0) | 0.215480 | 0.141393 | 0.308211 |  0.291338 |

## KernelRidge
Die Ergebnisse der KernelRidge Implementierung fielen deutlich schlechter aus als bei den anderen Verfahren. 
Auch dauerte der Klassifizierungs-Vorgang erheblich länger (ca. 5h). 
Das Ergebnis ist ohne Normalisierung.
 
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.300463    | 0.239059 | 0.357953  | 0.408895 |
