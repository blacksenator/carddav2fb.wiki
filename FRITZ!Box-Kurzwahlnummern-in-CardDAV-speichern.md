Im ersten FRITZ!Box Telefonbuch können bis zu 100 Kurzwahlen definiert werden (`**700` bis `**799`). Wobei die Nutzung von mehr als neun Kurzwahlnummern die Sinnhaftigkeit eigentlich ad absudum führt.
Dafür sprich auch noch folgender Punkt: FRITZ!Fon verwendet die Kurzwahlen `**702` bis `**709` aus dem ersten Telefonbuch der FRITZ!Box: ein langer Tastendruck auf eine der Zifferntasten von `2` bis `9` löst die entsprechende Kurzwahl direkt aus.

Pro Kontakt kann jeweils eine der Rufnummern einer Kurzwahl zugeordnet werden. Ein Prüfung auf einmalige Verwendung der Kurzwahl findet in der GUI der FRITZ!Box statt . Den Präfix `**70` bzw. `**7` fügt FRITZ!Box intern hinzu. 

Eine derartige Information kann in einer vCard bzw. auf einem CardDAV-Server nicht ohne weiteres abgebildet werden.
Es gibt jedoch in **carddav2fb** folgendene Workarounds:

a) Rücksicherung der Attribute aus der Fritz!Box:

Die Kurzwahlen werden mit Start von carddav2fb aus der FRITZ!Box ausgelesen und gespeichert. Zuordnungsmerkmal ist die UID des CardDAV-Servers. Vor der Konvertierung der neuen Daten in das FRITZ!Box-Format werden über UID passende Daten zugeordnet. 

b) Datenquelle CardDAV-Server:

Um die Kurzwahlnummer selbst im Datensatz zu führen, könnte selbstverständlich jedes ungenutzte Datenfeld verwendet werden. Im Sinne von guter IT sollte jedoch unbedingt ein dafür designiertes Datenfeld verwendet werden.

Der vCard Standard erlaubt optionale Parameter ([RFC-2524, Kap. 5.4](https://tools.ietf.org/html/rfc2425#section-5.4)) die mit "x-" oder "X-" beginnen (siehe auch: [Wikipedia](https://de.wikipedia.org/wiki/VCard#vCard-Erweiterungen)). Ein spezifisches Datenfeld, in diesem Anwendungsfall **X-FB-QUICKDIAL**, kann also dem vCard-Datensatz hinzugefügt werden und sollte auch von jedem CardDAV-Server toleriert werden.

Eine einfache Möglichkeit zur Felderweiterung besteht z.B. mit dem Tool [CardBook](https://cardbook.icu/forum/) - einem PlugIn für Thunderbird.

Für die Zuordnung der Rufnummer zur Kurzwahl wird das Standardmerkmal `PREF` (bevorzugt) als TYPE der Rufnummer verwendet. 'PREF' kann natürlich pro Kontakt mehrfach in Rufnummern definiert sein - widerspricht dann aber der Sinnhaftigkeit des Merkmals: die im Kontakt präferierte Rufnummer zu kennzeichnen.

In dieser Kombination wird also die im Feld `X-FB-QUICKDIAL` hinterlegte Kurzwahlnumer der ersten mit `PREF` gekenzeichneten Rufnummer des Kontaktes zugeordnet. Das jede Kurzwahl nur ein Mal im Telefonbuch verwendet ist wird überprüft. Damit besteht eine ausreichend stabile Entsprechung in der vCard bzw. CardDAV zu dem Datenmodell im FRITZ!Box-Telefonbuch. 

Zusammenfassung:
1. das Feld `X-FB-QUICKDIAL` für die Kurzwahl erstellen und verwenden
2. im Kontaktdatensatz des CardDAV-Servers die gewünschte Rufnummer als bevorzugt ('PREF') markieren
3. idealer Weise nur maximal neun Kurzwahlen definieren