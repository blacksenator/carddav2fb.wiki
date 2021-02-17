Aus einer Datensicherung (Konfigurationsdatei) kann man Telefonbuchdaten wie folgt extrahieren: Die *.export Datei enthält neben Abschnitten in Klartext, auch solche die verschlüsselt sind und teilweise HEX codierte Bereiche. Dazu zählt auch der Abschnitt mit Telefonbuchdaten, welcher zwischen den Abschnitten
```
**** BINFILE:phonebook
...
**** END OF FILE ****
```
zu finden ist.

Die Datei in einem geeigneten Editor öffnen, diesen Abschnitt markieren, kopieren und HEX [dekodieren](http://www.paulschou.com/tools/xlate/). Den dekodierten Text gleich am Anfang noch an folgender Stelle mit einem `?` ergänzen: `<?xml version="1.0" encoding="utf-8">`→`<?xml version="1.0" encoding="utf-8"?>` und als XML-Datei speichern. Anschließend kann mit geeigneten Programmen das XML bequem gelesen werden.

Zu beachten ist, dass in diesem Abschnitt keine Telefonbücher enthalten sind, die per Upload in die FRITZ!Box übertragen wurden, sondern nur solche, die per GUI oder von der FRITZ!Box selbst intern angelegt wurden. Also Telefonbücher, die per **carddav2fb** geladen wurden sind hier nicht gespeichert!

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)