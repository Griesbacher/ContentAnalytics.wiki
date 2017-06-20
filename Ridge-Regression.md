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

## RidgeClassifierCV 

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.227515    | 0.153039 | 0.326880  | 0.298640 |
| 2000     | 0.220596    | 0.148589 | 0.314031  | 0.293105 |


## KernelRidge
Die Ergebnisse der KernelRidge Implementierung fielen deutlich schlechter aus als bei den anderen Verfahren. 
Auch dauerte der Klassifizierungs-Vorgang erheblich länger (ca. 5h). 
Das Ergebnis ist ohne Normalisierung.
 
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.300463    | 0.239059 | 0.357953  | 0.408895 |
