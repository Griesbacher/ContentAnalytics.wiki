# Features - Vorverarbeitung
## Vorverabeitung
* Umgesetzt
    * Stemming
    * Lemmatizing
    * Stopword-Removal
    * Doppelte Buchstaben entfernen
    * Autocorrection
    * "Unbrauchbare" Tweets ausfiltern
* Nicht brauchbar
    * Alternativer Tokenizer: http://www.nltk.org/api/nltk.tokenize.html#module-nltk.tokenize.casual

## Features
* Umgesetzt
    * Tweet
    * Zeit
    * Wetterdaten extraktion z.B. 50°C -> hot
    * Synonyme für Wettertyp
* Plan
    * Sentiment

# Klassifikatoren
Allgemeines
* Bei s und k muss jeweils eine Summe von 1 enstehen
* Bei keinem Ergebnis muss "I can't tell" gesetzt werden
* Hirachische Klassifikation

## [[KNN]]
* Distanzfunktion mittesls Mittelwert und Gew. Mittelwert
* Ergebnis Trainingsdaten: RMSE: ~0.18

## Naive Bayes
* Positiver / negativer Termvector je Klasse
* Pro Klasse positive und negative Wahrscheinlichkeiten vergleichen und Klasse setzen, oder nicht setzen.
* Klassen werden als binär betrachtet, bei Ein- und Ausgabe
* Sehr schlechte Ergebnisse, RMSE:

| Overall  | Kind     | Sentiment | When     |
|----------|----------|-----------|----------|
| 0.659435 | 0.680943 | 0.618023  | 0.626793 |

## [[SVM]]
* jeweils eine Support Vector Machine pro Klasse
* zunächst mit Beispieldaten trainieren
* funktioniert am besten für die K-Klassen

## [[Ridge Regression]] / gradient boosting machine ([[GB]])


# Bewertungsverfahren
* RMSE über alle Werte als finales Maß
* RMSE pro Klassengruppe zur detalierteren Analyse
