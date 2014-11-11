* Alle Zeilenangabe basieren auf der alten Version, da nur diese im realen Anwendungsfall der Fehlerortvorhersage vorliegen

Bei der Klassifizierung werden die gelöschten Zeilen mit Zeilennummer klassifiziert, und die hinzugefügten als Annotation an die zugehörigen alten Zeilennummern angehängt und klassifziert.

Beispiel:

~~~
gemeinsameZeile
-gelöschteZeile
+neueZeile1
+neueZeile2
~~~

ergibt: Zeile 2 wurde gelöscht, an Zeile 2 wurden 2 Zeilen eingefügt

Das Mapping alte Zeile -> neue Zeile nimmt das SCM vor.