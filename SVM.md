## Support Vector Machine

Es wird die Bibliothek [scykit-learn](http://scikit-learn.org/stable/index.html) als [Support Vector Maschine](https://de.wikipedia.org/wiki/Support_Vector_Machine) Implementierung genutzt. Pro Klasse wird dabei zunächst eine SVM mit den Beispieldaten trainiert. Für jede Klasse wird im Klassifikationsschritt dann durch die SVM entschieden, ob der Tweet die Klasse erhalten soll, oder nicht.

## Verbesserungen
* Statt nur binär anzugeben, ob die Klasse enthalten ist, könnte auch eine Wahrscheinlichtkeit angegeben werden. Die scykit-learn Implementierung unterstützt das im Prinzip; Wird dann aber tierisch langsam
* Es wird eine SVM für jede Klasse angelegt. Das funktioniert für die K-Klassen gut, für S und W aber nicht. Jeweils nur einen Klassifikator für S und für W zu haben, könnte die Ergebnisse erheblich verbessern
* Bisher wurde noch nicht mit den vorverarbeiteten Daten getestet. Lemmatizing, Autokorrektur etc. werden sich wahrscheinlich positiv auf das Ergebnis auswirken
* Braucht im Moment *unglaublich viel RAM*. Vielleicht kan man das ändern

## Ergebnisse
Je mehr Tweets zum Trainieren verwendet werden, desto besser werden die Ergebnisse. Am besten funktioniert die Klassifikation der K-Klassen. Das Normalisieren der Klassen bringt einen kleinen Vorteil.

* --- index_60k_filtered_svm_1000.csv --- with 1000 training tweets and without normalizing the classes
    * Overall      RMSE: 0.237392
    * K(kind)      RMSE: 0.154598
    * S(sentiment) RMSE: 0.347026
    * W(when)      RMSE: 0.312999

* --- index_60k_filtered_svm_1000_normcls.csv --- with 1000 training tweets and normalizing the classes
    * Overall      RMSE: 0.234081
    * K(kind)      RMSE: 0.154598
    * S(sentiment) RMSE: 0.336055 <- slight improvement caused by class normalization
    * W(when)      RMSE: 0.312999

* --- index_60k_filtered_svm_2000_normcls.csv --- with 2000 training tweets and normalizing the classes
    * Overall      RMSE: 0.230057 <- overall improvement
    * K(kind)      RMSE: 0.151032
    * S(sentiment) RMSE: 0.324437
    * W(when)      RMSE: 0.316928 <- this however got worse!

* --- index_60k_filtered_svm_5000_normcls.csv --- with 5000 training tweets and normalizing the classes
    * Overall      RMSE: 0.224530
    * K(kind)      RMSE: 0.146955 <- still improvement! This seems to work well!
    * S(sentiment) RMSE: 0.314136
    * W(when)      RMSE: 0.313282 <- at least not worse...

* --- index_60k_filtered_svm_10000_normcls.csv --- with 10000 training tweets and normalizing the classes
    * Overall      RMSE: 0.221429
    * K(kind)      RMSE: 0.145574
    * S(sentiment) RMSE: 0.306823
    * W(when)      RMSE: 0.311512

* --- index_60k_filtered_svm_20000_normcls.csv --- with 20000 training tweets and normalizing the classes
    * Overall      RMSE: 0.217452
    * K(kind)      RMSE: 0.144079
    * S(sentiment) RMSE: 0.299260
    * W(when)      RMSE: 0.306466