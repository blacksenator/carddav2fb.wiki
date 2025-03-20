Seit Anfang 2020 bietet die FRITZ!OS deutlich umfangreichere Möglichkeiten um Online-Telefonbücher mit der FRITZ!Box zu synchronisieren. Bis dahin war dies nur auf wenige Provider beschränkt und für generische CardDAV-Server nicht möglich.

Hier finden sie einen Vergleich der Funktionen von **carddav2fb** zu der direkten Einbindung: 

|Feature|FRITZ!OS|carddav2fb (andig)|carddav2fb (mein Fork)|
|:------|--------|------------------|----------------------------|
|Ausführung (Netzwerkdevice)|[FRITZ!Box][7]|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|
|Synchronisierungsrichtung|[bidirektional][0] (beim Namen wird nur das Attribut **FN** berücksichtigt, also haben Anpassungen hier keine Auswirkungen auf die Attribute **N** und **ORG**)|unidirektional (nur upload)|unidirektional (nur upload)|
|[Synchronisierungszeitpunkt][0]|einmal pro 24h oder manuell ausgelöst in der FRITZ!Box|[beliebig][8]|[beliebig][8]|
|[vCard Version][1]|3.0, ?|3.0, 4.0|3.0, 4.0|
|Mehrere Quellen (Server) zu einem Telefonbuch zusammenführen||[✓][2]|[✓][2]|
|Zieltelefonbuch|nicht das erste (?)|beliebig ([bis zu 10][4])|beliebig ([bis zu 10][4])|
|Aus ein oder mehreren Quellen verschiedene Telefonbücher erstellen||[✓][2]|[✓][2]|
|lokale VCF verwenden||✓|✓|
|Google Kontakte|✓|**nein** (wird nicht implementiert, da Google eine aufwändige Authorisierung verlangt)|**nein** (wird nicht implementiert, da Google eine aufwändige Authorisierung verlang)|
|Ein- und Auschluss von Kategorien (CATEGORIES)||✓|✓|
|Ein- und Auschluss von Gruppen (iCloud)||✓|✓|
|Namenskonvertierung konfigurierbar|**nein** (es wird nur **FN** berücksichtigt)|✓ (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|✓ (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|
|Rufnummernkonvertierung konfigurierbar||✓|✓|
|Rufnummerntype-Konvertierung konfigurierbar||[✓][3]|[✓][3]|
|[Handhabung von mehr als 9 Rufnummern pro Kontakt][6]||Aufteilung in einen weiteren Kontakt|Aufteilung in einen weiteren Kontakt|
|Übernahme Kontaktbilder vom Server für FRITZ!Fon|JPEG, ?|[JPEG, PNG][5]|[JPEG, PNG][5]|
|Übernahme Kontaktbilder aus VCF für FRITZ!Fon|entfällt (s.o.)|[JPEG, PNG][5]|[JPEG, PNG][5]|
|Berücksichtigung von Kurzwahl, Vanity & internen Nummern|nein, weil nicht das erste Telefonbuch verwendet wird|✓|✓|
|Sicherung und Wiederherstellung von Kurzwahl, Vanity & internen Nummern|nicht erforderlich, da das Telefonbuch nicht überschrieben wird und weil nicht das erste Telefonbuch verwendet wird|✓|✓|
|Reihenfolge der Rufnummern(-typen) im Kontakt konfigurierbar||[✓][3]|[✓][3]|
|Kurzwahlnummern 2 - 9 als Hintergrundbild im FRITZ!Fon||[✓][9]|[✓][9]|
|zusätzliche Wildcard-Nummern mit Stern an Stelle der Durchwahl|||[✓][10]|
|Rückkanal für neue/geänderte Telefonbucheinträge|bidirektionale Synchronisierung (s.o.)||[E-Mail mit geänderter/neuer Rufnummer als vCard-File (VCF)][11]|
|Synchronisierung FRITZ!adr (FRITZ!fax)|||[✓][12]|
|Sicherung in vCard-File (VCF) inkl. Kontaktbilder|||✓|
|Konvertierung in andere Formate (nachgelagerte XML-Telefonbuchformate basierend auf dem FRITZ!Box Telefonbuch)|||• [Cisco][13]<br>• [Grandstream][13]<br>• [jFritz (kein IP Phone aber gleiches Format)][13]<br>• [snom][13]<br>• [Yealink][13]|


[zurück](https://github.com/blacksenator/carddav2fb/wiki#basics)

[0]: https://fritzhelp.avm.de/help/de/FRITZ-Box-7590/avm/024p1/hilfe_fon_online_telefonbuch_sync
[1]: https://de.wikipedia.org/wiki/VCard#Beispiele
[2]: https://github.com/blacksenator/carddav2fb/wiki/Konfiguration-f%C3%BCr-ein-oder-mehrere-Telefonb%C3%BCcher
[3]: https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten
[4]: https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7590/179_Maximale-Anzahl-Telefonbucheintrage-in-Telefonbuchern-der-FRITZ-Box/
[5]: https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern
[6]: https://fritzhelp.avm.de/help/de/FRITZ-Box-7590/avm/024p1/hilfe_fon_telefonbucheintrag
[7]: https://fritz.com/service/wissensdatenbank/dok/FRITZ-Box-7590/1348_Telefonbuch-eines-Online-Anbieters-nutzen/
[8]: https://github.com/blacksenator/carddav2fb/wiki/CRON-Job-f%C3%BCr-regelm%C3%A4%C3%9Fige-Uploads-anlegen
[9]: https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon
[10]: https://github.com/blacksenator/carddav2fb/wiki/Rufnummern-mit-wildcards
[11]: https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben
[12]: https://github.com/BlackSenator/carddav2fb/wiki/FAX-Nummern-f%C3%BCr-FRITZ!Fax-(fax4box)-aktuell-halten
[13]: https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen