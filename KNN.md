Als Distanzfunktion wird der TF-IDF Algorithmus von Elasticsearch verwendet. Dies hat den Grund, dass die Indexierung von Elasticsearch den TF-IDF um den Faktor 100 beschleunigt, verglichen mit einer Implementierung basierend auf den Biblotheken sklearn und nltk.

Zur Berechnung des Ergebnisses wurde der einfach Durchschnitt und der gewichtete Durchschnitt verwendet. Als Gewichte des gewichteten Durchschnitts wird der Score von Elasticsearch verwendet. Dies hat sich als vorteilhafter herrausgestellt gegenüber den normalen Durchschnitts.

