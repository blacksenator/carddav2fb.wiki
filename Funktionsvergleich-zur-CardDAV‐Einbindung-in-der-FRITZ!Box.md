Seit Anfang 2020 bietet die FRITZ!OS deutlich umfangreichere Möglichkeiten um Online-Telefonbücher mit der FRITZ!Box zu synchronisieren. Bis dahin war dies nur auf wenige Provider beschränkt und für generische CardDAV-Server nicht möglich.

Hier finden sie einen Vergleich der Funktionen von **carddav2fb** zu der direkten Einbindung: 

|Feature|FRITZ!OS|carddav2fb (andig)|carddav2fb (mein Fork)|
|:------|--------|------------------|----------------------------|
|Ausführung|auf der FRITZ!Box|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|
|Synchronisierungsrichtung|bidirektional (beim Namen wird nur das Attribut **FN** berücksichtigt, also haben Anpassungen hier keine Auswirkungen auf die Attribute **N** und **ORG**)|unidirektional (nur upload)|unidirektional (nur upload)|
|Synchronisierungszeitpunkt|1x 24h oder manuell in der FRITZ!Box GUI|beliebig|beliebig|
|[vCard Version][1]|3.0, ?|3.0, 4.0|3.0, 4.0|
|[Mehrere Quellen (Server) zu einem Telefonbuch zusammenführen][2]||✓|✓|
|Zieltelefonbuch|nicht das erste (?)|beliebig ([bis zu 10][4])|beliebig ([bis zu 10][4])|
|Aus ein oder mehreren Quellen verschiedene Telefonbücher erstellen||✓|✓|
|lokale VCF verwenden||✓|✓|
|Google Kontakte|✓|**nein** (wird nicht implementiert, da Google eine aufwändige Authorisierung verlangt)|**nein** (wird nicht implementiert, da Google eine aufwändige Authorisierung verlang)|
|Ein- und Auschluss von Kategorien (CATEGORIES)||✓|✓|
|Ein- und Auschluss von Gruppen (iCloud)||✓|✓|
|Namenskonvertierung konfigurierbar|**nein** (keine alphabetische Sortierung z.B. nach [Nachnamen, Vornamen], da nur das Attribut **FN** berücksichtigt wird)|ja (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|ja (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|
|Rufnummernkonvertierung konfigurierbar||✓|✓|
|[Rufnummerntype-Konvertierung konfigurierbar][3]||✓|✓|
|[Übernahme Kontaktbilder vom Server für FRITZ!Fon][5]|JPEG, ?|JPEG, PNG|JPEG, PNG|
|[Übernahme Kontaktbilder aus VCF für FRITZ!Fon][7]|entfällt (s.o.)|JPEG, PNG|JPEG, PNG|
|Berücksichtigung von Kurzwahl, Vanity & internen Nummern|nein, weil nicht das erste Telefonbuch verwendet wird|✓|✓|
|Sicherung und Wiederherstellung von Kurzwahl, Vanity & internen Nummern|nicht erforderlich, da das Telefonbuch nicht überschrieben wird und weil nicht das erste Telefonbuch verwendet wird|✓|✓|
|[Reihenfolge der Rufnummern(-typen) im Kontakt konfigurierbar][8]||✓|✓|
|[Kurzwahlnummern 2 - 9 als Hintergrundbild im FRITZ!Fon][9]||✓|✓|
|zusätzliche Wildcard-Nummern mit Stern an Stelle der Durchwahl|||[✓][10]|
|Rückkanal für neue/geänderte Telefonbucheinträge|bidirektionale Synchronisierung (s.o.)||[E-Mail mit geänderter/neuer Rufnummer als vCard-File (VCF)][11]|
|Synchronisierung FRITZ!adr (FRITZ!fax)|||[✓][12]|
|Sicherung in vCard-File (VCF) inkl. Kontaktbilder|||✓|
|Konvertierung in andere Formate (nachgelagerte Telefonbuchformate basierend auf dem FRITZ!Box Telefonbuch)|||• [Cisco][13]<br>• [Grandstream][13]<br>• [jFritz (kein IP Phone aber gleiches Format)][13]<br>• [snom][13]<br>• [Yealink][13]|


[zurück](https://github.com/blacksenator/carddav2fb/wiki#basics)

[1]: https://de.wikipedia.org/wiki/VCard#Beispiele
[2]: https://github.com/blacksenator/carddav2fb/wiki/Konfiguration-f%C3%BCr-ein-oder-mehrere-Telefonb%C3%BCcher
[3]: https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten
[4]: https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7590/179_Maximale-Anzahl-Telefonbucheintrage-in-Telefonbuchern-der-FRITZ-Box/
[5]: https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern
[6]: https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7590/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/
[7]: https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern
[8]: https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten
[9]: https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon
[10]: https://github.com/blacksenator/carddav2fb/wiki/Rufnummern-mit-wildcards
[11]: https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben
[12]: https://github.com/BlackSenator/carddav2fb/wiki/FAX-Nummern-f%C3%BCr-FRITZ!Fax-(fax4box)-aktuell-halten
[13]: https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen