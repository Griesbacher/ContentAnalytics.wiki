# Features - Vorverarbeitung
## Vorverabeitung
* Umgesetzt
    * Stemming
        * Stemming wurde mit Hilfe von NLTK realisiert, führt jedoch nur zu mangelhaften Ergebnissen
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

## [[Ridge Regression]]

## [[GB]]


# Bewertungsverfahren
* RMSE über alle Werte als finales Maß
* RMSE pro Klassengruppe zur detalierteren Analyse

# Ergebnisse
## Top Ergebnisse je Klasse
| Key | Value | File |
| --- | ----- | ---- |
| k1 | 0.0622081301959 | index_60k_filtered_certain_spelled_lemed_gb_60000_percent_weighted_normalized.csv |
| k2 | 0.135013553154 | index_60k_filtered_spelled_lemed_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k3 | 0.0523166765911 | index_60k_filtered_spelled_lemed_gb_45000_weatherfilterd_percent_weighted_normalized.csv |
| k4 | 0.154379789449 | index_60k_filtered_certain_spelled_lemed_gb_60000_percent_weighted_normalized.csv |
| k5 | 0.0647226192378 | index_60k_filtered_certain_spelled_lemed_gb_60000_percent_weighted_normalized.csv |
| k6 | 0.0191941214749 | index_60k_filtered_stopped_spelled_lemed_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k7 | 0.245919014825 | index_60k_filtered_stopped_spelled_lemed_gb_1000_percent_weighted_normalized.csv |
| k8 | 0.0395491406067 | index_60k_filtered_stopped_spelled_lemed_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k9 | 0.145068268978 | index_60k_filtered_stopped_spelled_knn_avg_13.csv |
| k10 | 0.105388503864 | index_60k_filtered_spelled_lemed_gb_25000_percent_weighted_multi_class_tense_sentiment_normalized.csv |
| k11 | 0.0669869170227 | index_60k_filtered_spelled_lemed_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k12 | 0.102325122839 | index_60k_filtered_stopped_spelled_lemed_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k13 | 0.131573610643 | index_60k_filtered_certain_spelled_lemed_gb_60000_percent_weighted_normalized.csv |
| k14 | 0.0418868267377 | index_60k_filtered_stopped_spelled_gb_58045_weatherfilterd_percent_weighted_normalized.csv |
| k15 | 0.0717571704421 | index_60k_filtered_certain_spelled_lemed_gb_60000_percent_weighted_normalized.csv |
| s1 | 0.111891062734 | index_60k_filtered_spelled_lemed_gb_25000_percent_weighted_multi_class_tense_sentiment_normalized.csv |
| s2 | 0.253939345132 | index_60k_filtered_spelled_lemed_knn_weighted_avg_13.csv |
| s3 | 0.219171091776 | index_60k_filtered_spelled_lemed_knn_weighted_avg_13.csv |
| s4 | 0.247857696617 | index_60k_filtered_spelled_lemed_gb_25000_percent_weighted_multi_class_tense_sentiment_normalized.csv |
| s5 | 0.2119527528 | index_60k_filtered_spelled_lemed_knn_weighted_avg_normed_13.csv |
| w1 | 0.28727253927 | index_60k_filtered_knn_weighted_avg_13.csv |
| w2 | 0.182719331986 | index_60k_filtered_knn_weighted_avg_normed_13.csv |
| w3 | 0.227619479853 | index_60k_filtered_knn_weighted_avg_normed_13.csv |
| w4 | 0.151652441093 | index_60k_filtered_certain_knn_weighted_avg_normed_13.csv |

Gesamt bester RMSE: 0.159257