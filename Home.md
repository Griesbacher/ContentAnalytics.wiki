# Features - Vorverarbeitung
## Vorverabeitung
* Umgesetzt
    * Stemming
    * Lemmatizing
    * Stopword-Removal
* Plan
    * Doppelte Buchstaben entfernen
    * Autocorrection
    * Alternativer Tokenizer: http://www.nltk.org/api/nltk.tokenize.html#module-nltk.tokenize.casual
    * "Unbrauchbare" Tweets ausfiltern

## Features
* Umgesetzt
    * Tweet
* Plan
    * Sentiment
    * Zeit
    * Wetterdaten extraktion z.B. 50°C -> hot
    * Synonyme für Wettertyp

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
* Klassen werden als binär betrachtet

## [[SVM]]
* jeweils eine Support Vector Machine pro Klasse
* zunächst mit Beispieldaten trainieren
* funktioniert am besten für die K-Klassen

## Ridge Regression / gradient boosting machine


# Bewertungsverfahren
* RMSE über alle Werte als finales Maß
* RMSE pro Klassengruppe zur detalierteren Analyse
