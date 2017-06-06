## Support Vector Machine

Es wird die Bibliothek [scykit-learn](http://scikit-learn.org/stable/index.html) als [Support Vector Maschine](https://de.wikipedia.org/wiki/Support_Vector_Machine) Implementierung genutzt. Pro Klasse wird dabei zunächst eine SVM mit den Beispieldaten trainiert. Für jede Klasse wird im Klassifikationsschritt dann durch die SVM entschieden, ob der Tweet die Klasse erhalten soll, oder nicht.

## Verbesserungen
* Statt nur binär anzugeben, ob die Klasse enthalten ist, könnte auch eine Wahrscheinlichtkeit angegeben werden. Die scykit-learn Implementierung unterstützt das im Prinzip.