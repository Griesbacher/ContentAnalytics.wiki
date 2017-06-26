# Features - Vorverarbeitung
## Vorverabeitung
* Umgesetzt
    * Stemming
        * Stemming wurde mit Hilfe von NLTK realisiert, führt jedoch nur mangelhafte Ergebnissen
    * Lemmatizing
        * Lemming wurde mit einer leicht angepassten Technik, ebenso mittels NLTK realisiert und liefert sehr gute Resultate
    * Stopword-Removal
        * Wurde ebenso mit der NLTK Stopword liste realisiert
    * Doppelte Buchstaben entfernen
        * Dies wurde durch Regex filter umgesetzt, so dass mehrere Buchstaben zu einem oder zwei werden, dies ist mit in der Autokorrektur enthalten
    * Autocorrection
        * Hier wird primär mit der Wortbibliothek enchant gearbeitet. Ist ein Wort unbekannt, werden alle mehrfachen Buchstaben zu einem bzw. zu zwei reduziert. Anschließend werden beide Ergebnisse erneut geprüft, falls noch kein Treffer vorliegt, werden nun zu beiden Wörtern Vorschläge eingeholt und jener gewählt der die geringst Levenshtein Entfernung hat
    * "Unbrauchbare" Tweets ausfiltern
        * Als unbrauchbar werden Tweets gekennzeichnet die in den Feldern k7, s1 oder w3 einen Wert größer 0.7 haben. Bei der Testmenge sind dies ca. 17.000 Tweets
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
