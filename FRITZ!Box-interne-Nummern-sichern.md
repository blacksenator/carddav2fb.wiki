Die FRITZ!Box speichert eigene Daten (z.b. die interen Rufnummern der konfigurierten Telefongeräte im interen Telefonbuch **258**. In den FRITZ!Box Telefonbüchern können aber auch eigene interne Rufnummern z.B. `**611#612` als [Gruppenruf](https://avm.de/service/fritzbox/fritzbox-7590/wissensdatenbank/publication/show/1148_Interne-Rufgruppe-in-FRITZ-Box-einrichten-Gruppenruf/) hinterlegt werden.
Diese Daten würden bei einem Upload vom CardDAV-Server überschrieben werden, weil sie dort wohl sicher nicht als Kontakt angelegt sind (was ja auch nahelegend ist)!

**carddav2fb** bietet dazu die Rücksicherung dieser internen Nummern innerhalb der FRITZ!Box: Interne Nummern werden mit Start von **carddav2fb** aus der FRITZ!Box ausgelesen und gespeichert. Da als Zuordnungsmerkmal keine UID des CardDAV-Servers vorliegen kann wird eine eigene UID vergeben. Nach der Konvertierung der neuen Daten in das FRITZ!Box-Format werden diese interen Nummern wieder ergänzt.

Die beim Programmstart aus dem Telefonbuch eingelesenen Daten werden im FRITZ!Box internen Speicher im Ordner `\\Fritz-nas\fritz.nas\FRITZ\mediabox` in der Datei `Attributes.csv` gespeichert. Vorher wird eine evtl. vorhandene Datei gleichen Namens als `Attributes.csv.bak` gesichert.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)