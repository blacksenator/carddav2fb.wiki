Sollte **carddav2fb** etwas können, was derzeit nicht im Funktionsumfang enthalten ist, dann gibt es zwei Wege:
1. im [IP Phone Forum](https://www.ip-phone-forum.de/forums/andere-software.498/) wird das Programm hauptsächlich [hier](https://www.ip-phone-forum.de/threads/carddav-to-fritzbox-2-0-neue-version-verf%C3%BCgbar.298117/) hinsichtlich neuer Features diskutiert

2. wenn Du PHP programmieren kannst, dann beteilige dich doch an der Entwicklung:
* wenn noch nicht erfolgt, dann melde Dich bei [GitHub](https://github.com) an
* zieh einen Fork vom [master von andig](https://github.com/andig/carddav2fb)  
* kodiere die gewünschte Funktionalität in einem Feature-Branch Deiner [Git-Umgebung](https://studi.f4.htw-berlin.de/www/help/tutorial/git/)
* pushe den Branch und stelle einen Pull-Request zurück in den [master von andig](https://github.com/andig/carddav2fb)

Vorbereitete Erweiterungen:
* Umwandlung von Profilbildern, die nicht als JPEG oder PNG vorliegen. Sofern CardDAV-Server z.B. [WebP](https://de.wikipedia.org/wiki/WebP) oder [HEIF](https://de.wikipedia.org/wiki/High_Efficiency_Image_File_Format) als Speicherformat verwenden, kann - sofern mit PHP möglich - eine Konvertierung in JPEG ergänzt werden.

Noch nicht produktiv verfügbare Ideen (Prototypen auf der Werkbank):
* Splitt des Upload in zwei Telefonbücher: in das erste (zur Verteilung auf die FRITZ!Fon) kommen die Kontakte aus deinem Upload, deren Rufnummer in der aktuellen Anrufliste (nur ausgehend?) enthalten sind. Die übrigen Kontakte kommen in ein zweites Telefonbuch (Hintergrund) das dann i.d.R. nur zur Anzeige der Anrufer dient (so er/sie/es aktuell nicht im ersten Telefonbuch enthalten ist).
Vorteil: man scrollt auf dem FRITZ!Fon nur durch wenige Einträge, welche aktuell im Umlauf sind.
Nachteil: Tante Hilde, der man nur einmal im Jahr zum Geburtstag gratuliert, ist nicht (mehr) im zugeordneten Telefonbuch enthalten (nach dem nächsten Upload aber schon).
* saveCommand: Sicherung des FRITZ!Box Telefonbuch inkl. Anruferbild als VCF-Datei. Das ist ein wenig tricky, weil dabei aus dem einen Feld `realName` der/die Namen(-sbestandteile) für `FN` und `N` oder `ORG` geparst werden müssen.   
* Export der Kontakte für IP-Schnurtelefone wie z.B. Grandstream oder snom; die erforderlichen XML-Strukturen und grundsätzliche Vorgehensweise ist bereits konzipiert und kann umgesetzt werden sofern Bedarf und Interesse besteht
* ...

[zurück](https://github.com/blacksenator/carddav2fb/wiki#basics)