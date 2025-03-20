Im ersten FRITZ!Box Telefonbuch können bis zu 100 Kurzwahlen definiert werden (`**700` bis `**799`). Wobei die Nutzung von mehr als neun Kurzwahlnummern die Sinnhaftigkeit eigentlich ad absurdum führt.
Dafür sprich auch noch folgender Punkt: FRITZ!Fon verwendet die Kurzwahlen `**702` bis `**709` aus dem ersten Telefonbuch der FRITZ!Box: ein langer Tastendruck auf eine der Zifferntasten von `2` bis `9` löst die entsprechende Kurzwahl direkt aus.

Pro Kontakt kann jeweils eine der Rufnummern einer Kurzwahl zugeordnet werden. Ein Prüfung auf einmalige Verwendung der Kurzwahl findet in der GUI der FRITZ!Box statt . Den Präfix `**70` bzw. `**7` fügt FRITZ!Box intern hinzu. 

Eine derartige Information kann in einer vCard bzw. auf einem CardDAV-Server nicht ohne weiteres abgebildet werden.
Es gibt jedoch in **carddav2fb** folgenden Workaround:

Rücksicherung der Attribute aus der Fritz!Box: Die Kurzwahlen werden mit Start von carddav2fb aus der FRITZ!Box ausgelesen und gespeichert. Zuordnungsmerkmal ist die UID des CardDAV-Servers. Vor der Konvertierung der neuen Daten in das FRITZ!Box-Format werden über UID passende Daten zugeordnet.

Die eingelesenen Daten werden im FRITZ!Box **internen** Speicher im Ordner `\\Fritz-nas\fritz.nas\FRITZ\mediabox` in der Datei `Attributes.csv` gespeichert. Vorher wird eine evtl. bereits vorhandene Datei gleichen Namens als `Attributes.csv.bak` gesichert.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)