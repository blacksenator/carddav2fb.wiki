Die FRITZ!Box bietet die Möglichkeit, Anrufer aus dem Telefonbuch zu identifizieren, auch wenn nicht die komplette Nebenstellennummer aufgeführt ist. Voraussetzung ist, dass im Kontakt die Rufnummer nach Vorwahl und Basisnummer mit einem Stern ('*' = asterisk) als Platzhalter endet.

Diese Version von **cardav2fb** ermöglicht es, beim Erstellen des Telefonbuches für die FRITZ!Box solche zusätzlichen FRITZ!Box-spezifischen Rufnummern dem jeweiligen Kontakt hinzuzufügen. Dazu muss in der Konfigurationsdatei der Parameter `'wildcardNumber' => true` gesetzt werden. Damit die richtige Rufnummer entsprechend geändert hinzugefügt werden kann sind folgende Voraussetzungen zu erfüllen:
1. das Feld Organisation `[ORG]` muss gefüllt sein
2. die Rufnummer muss auf `0` enden
3. die Rufnummer muss als geschäftlich gekennzeichnet sein `WORK` oder `MAIN`
4. die Rufnummer muss als preferiert (Favorit) gekennzeichet sein: `PREF` 

Kommen alle diese Merkmale zusammen, 
```console
ORG:Bundesnetzagentur
TEL;TYPE=WORK,PREF:0291-99550
TEL;TYPE=WORK:0291 / 9955 - 206
```
dann wird
"0291-99550" wird zu "02919955*" dupliziert. Im Kontakt finden sich dann beide Nummern.

Zu beachten ist, dass diese duplizierte Wildcard-Nummer **immer** als letzte Nummer einsortiert wird - unabhängig von der festgelegten [Sortierreihenfolge][1] der Telefontypen. Damit wird sichergestellt, dass diese Nummer auf dem FRITZ!Fon nicht aus Versehen gewählt wird.

[1]:  https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)