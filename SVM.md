## Support Vector Machine

Es wird die Bibliothek [scykit-learn](http://scikit-learn.org/stable/index.html) als [Support Vector Maschine](https://de.wikipedia.org/wiki/Support_Vector_Machine) Implementierung genutzt. Pro Klasse wird dabei zunächst eine SVM mit den Beispieldaten trainiert. Für jede Klasse wird im Klassifikationsschritt dann durch die SVM entschieden, ob der Tweet die Klasse erhalten soll, oder nicht.
Als Alternative besteht auch die Möglichkeit, für S und W jeweils eine svm zu nutzen.

## Verbesserungen
* Statt nur binär anzugeben, ob die Klasse enthalten ist, könnte auch eine Wahrscheinlichtkeit angegeben werden. Die scykit-learn Implementierung unterstützt das im Prinzip; Wird dann aber tierisch langsam **(erledigt)**
* Es wird eine SVM für jede Klasse angelegt. Das funktioniert für die K-Klassen gut, für S und W aber nicht. Jeweils nur einen Klassifikator für S und für W zu haben, könnte die Ergebnisse erheblich verbessern **(erledigt, bringt nichts)**
* Bisher wurde noch nicht mit den vorverarbeiteten Daten getestet. Lemmatizing, Autokorrektur etc. werden sich wahrscheinlich positiv auf das Ergebnis auswirken **(erledigt, kaum Verbesserung)**
* Braucht im Moment *unglaublich viel RAM*. Vielleicht kann man das ändern. **(Temporäre Lösung: dicken Server verwenden.)**

## Ergebnisse
Je mehr Tweets zum Trainieren verwendet werden, desto besser werden die Ergebnisse. Am besten funktioniert die Klassifikation der K-Klassen. Das Normalisieren der Klassen bringt nur einen kleinen Vorteil beim Sentiment.
Jeweils nur eine SVM für alle S und alle W Klassen zu verwenden bringt nichts und produziert nur unbrauchbare Ergebnisse.

Alle Ergebnisse wurden mit Normalisierung angegeben, außer die ersten.

### Ergebnis ohne Normalisierung oder Vorverarbeitung der Klassen:

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.237392    | 0.154598 | 0.347026  | 0.312999 |

\# Tweets = Anzahl Tweets in der Trainingsmenge

### Ergebnisse ohne Vorverarbeitung:

| File | Gesamt RMSE | Kind | Sentiment | When | s1 | s2 | s3 | s4 | s5 | w1 | w2 | w3 | w4 | k1 | k2 | k3 | k4 | k5 | k6 | k7 | k8 | k9 | k10 | k11 | k12 | k13 | k14 | k15 |
|------|------------|------|-----------|------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| index_60k_filtered_svm_1000_normcls.csv | 0.234081 | 0.154598 | 0.336055 | 0.312999 | 0.128287 | 0.403674 | 0.387069 | 0.351098 | 0.334908 | 0.441779 | 0.254210 | 0.307037 | 0.194452 | 0.101347 | 0.178795 | 0.064890 | 0.215843 | 0.136944 | 0.035179 | 0.334582 | 0.044809 | 0.173172 | 0.161613 | 0.095700 | 0.136558 | 0.153013 | 0.078163 | 0.134505 |
| index_60k_filtered_svm_2000_normcls.csv | 0.230057 | 0.151032 | 0.324437 | 0.316928 | 0.132075 | 0.385738 | 0.363768 | 0.344268 | 0.330472 | 0.441589 | 0.257617 | 0.318461 | 0.197456 | 0.097300 | 0.172432 | 0.064371 | 0.211797 | 0.124318 | 0.028502 | 0.323135 | 0.045426 | 0.178118 | 0.148897 | 0.092444 | 0.139825 | 0.157345 | 0.077111 | 0.136073 |
| index_60k_filtered_svm_10000_normcls.csv | 0.221429 | 0.145574 | 0.306823 | 0.311512 | 0.129822 | 0.359634 | 0.343850 | 0.328407 | 0.313732 | 0.427527 | 0.258208 | 0.313844 | 0.200523 | 0.088982 | 0.176388 | 0.064334 | 0.208360 | 0.120596 | 0.028582 | 0.296503 | 0.043978 | 0.183210 | 0.140938 | 0.084988 | 0.132688 | 0.165571 | 0.054252 | 0.132169 |
| index_60k_filtered_svm_20000_normcls.csv | 0.217452 | 0.144079 | 0.299260 | 0.306466 | 0.132014 | 0.348795 | 0.336299 | 0.319572 | 0.305736 | 0.417750 | 0.252999 | 0.310448 | 0.201951 | 0.084014 | 0.173223 | 0.064682 | 0.204937 | 0.118520 | 0.030014 | 0.288731 | 0.044788 | 0.186274 | 0.139749 | 0.086455 | 0.135556 | 0.168664 | 0.052268 | 0.128672 |

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.234081    | 0.154598 | 0.336055  | 0.312999 |
| 2000     | 0.230057    | 0.151032 | 0.324437  | 0.316928 |
| 5000     | 0.224530    | 0.146955 | 0.314136  | 0.313282 |
| 10000    | 0.221429    | 0.145574 | 0.306823  | 0.311512 |
| 20000    | 0.217452    | 0.144079 | 0.299260  | 0.306466 |
| 60000    | 0.207466    | 0.140300 | 0.288124  | 0.284021 |

### Ergebnisse mit Probabilities:

Hier wurden die Klassen nicht binär ausgegeben, sondern jeweils die Wahscheinlichkeiten für das auftreten der Klassen angegeben.

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000 (nur 500 klassifiziert)    | 0.190423    | 0.144296 | 0.252711  | 0.244248 |
| 1000     | 0.189304    | 0.143077 | 0.251116  | 0.243773 |
| 5000     | 0.181421    | 0.140569 | 0.237880  | 0.229457 |
| 10000    | 0.179589    | 0.139856 | 0.233463  | 0.228107 |

Für 1000 Tweets war die Ausführungszeit auf dem Server < 1h, für 5000 > 5h und für 10000 wesentlich > 10h (wahrscheinlich eher > 15h).

### Ergebnisse mit separaten SVMS für S und W Klassen:

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.385084    | 0.154598 | 0.557173  | 0.641917 |
| 2000     | 0.384248    | 0.151032 | 0.557274  | 0.641986 |
| 5000     | 0.383486    | 0.146955 | 0.557226  | 0.642853 |

### Ergebnisse mit separaten SVMS für S und W Klassen mit mehreren Klassen gefittet:

| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 1000     | 0.246100    | 0.154424 | 0.373127  | 0.316127 |

### Ergebnisse mit Lemmatizing:
| # Tweets | Gesamt RMSE | Kind     | Sentiment | When     |
|----------|-------------|----------|-----------|----------|
| 5000     | 0.228749    | 0.161180 | 0.316597  | 0.302065 |