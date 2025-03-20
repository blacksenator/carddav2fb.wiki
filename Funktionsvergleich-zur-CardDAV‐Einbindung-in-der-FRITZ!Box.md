|Feature|FRITZ!OS|carddav2fb (andig)|carddav2fb (mein Fork)|
|:------|--------|------------------|----------------------|
|Ausführung|auf der FRITZ!Box|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|zusätzliches Device im Netzwerk (NAS, RasbPi, ...)|
|Synchronisierungsrichtung|bidirektional (beim Namen wird nur das Attribut **FN** berücksichtigt, also haben Anpassungen hier keine Auswirkungen auf die Attribute **N** und **ORG**)|unidirektional (nur download)|unidirektional (nur download)|
|Synchronisierungszeitpunkt|1x 24h oder manuell in der FRITZ!Box GUI|beliebig|beliebig|
|[vCard Version][1]|3.0, ?|3.0, 4.0|3.0, 4.0|
|[Mehrere Quellen (Server) zu einem Telefonbuch zusammenführen][2]|nein|ja|ja|
|lokale VCF verwenden|nein|ja|ja|
|Google Kontakte|ja|**nein** (und kommt auch nicht, da Google eine aufwändige Authorisierung verlangt)|**nein** (und kommt auch nicht, da Google eine aufwändige Authorisierung verlang)|
|Ein- und Auschluss von Kategorien (CATEGORIES)|nein|ja|ja|
|Ein- und Auschluss von Gruppen (iCloud)|nein|ja|ja|
|Namenskonvertierung konfigurierbar|nein (keine alphabetische Sortierung z.B. nach [Nachnamen, Vornamen], da nur das Attribut **FN** berücksichtigt wird)|ja (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|ja (nach diversen Regeln unter Berücksichtigung von FN, N, NICKNAME und ORG)|
|Rufnummernkonvertierung konfigurierbar|nein|ja|ja|
|[Rufnummerntype-Konvertierung konfigurierbar][3]|nein|ja|ja|
|Zieltelefonbuch|nicht das erste (?)|beliebig ([bis zu 10][4])|beliebig ([bis zu 10][4])|
|[Übernahme Kontaktbilder vom Server für FRITZ!Fon][5]|[nur Google][6]|JPEG, PNG|JPEG, PNG|
|[Übernahme Kontaktbilder aus VCF für FRITZ!Fon][7]|entfällt (s.o.)|JPEG, PNG|JPEG, PNG|
|Berücksichtigung von Kurzwahl, Vanity & internen Nummern|nein, weil nicht das erste Telefonbuch verwendet wird|ja|ja|
|Sicherung und Wiederherstellung von Kurzwahl, Vanity & internen Nummern|nicht erforderlich, da das Telefonbuch nicht überschrieben wird und weil nicht das erste Telefonbuch verwendet wird|ja|ja|
|[Reihenfolge der Rufnummern(-typen) im Kontakt konfigurierbar][8]|nein|ja|ja|

|[URL='https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon']Kurzwahlnummern 2 - 9 als Hintergrundbild im FRITZ!Fon[/URL]|nein|ja|ja|

|zusätzliche Wildcard-Nummern mit Stern an Stelle der Durchwahl|nein|nein|[URL='https://github.com/blacksenator/carddav2fb/wiki/Rufnummern-mit-wildcards']ja[/URL]|

|Rückkanal für neue/geänderte Telefonbucheinträge|bidirektionale Synchronisierung (s.o.)|nein|[URL='https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben']E-Mail mit geänderter/neuer Rufnummer als vCard-File (VCF)[/URL]|

|Synchronisierung FRITZ!adr (FRITZ!fax)|nein|nein|[URL='https://github.com/BlackSenator/carddav2fb/wiki/FAX-Nummern-f%C3%BCr-FRITZ!Fax-(fax4box)-aktuell-halten']ja[/URL]|

|Sicherung in vCard-File (VCF) inkl. Kontaktbilder|nein|nein|ja|

|Konvertierung in andere Formate
(nachgelagerte Telefonbuchformate basierend auf dem FRITZ!Box Telefonbuch)|nein|nein|
|
- [URL='https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen']Cisco[/URL]
- [URL='https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen']Grandstream[/URL]
- [URL='https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen']jFritz (kein IP Phone aber gleiches Format)[/URL]
- [URL='https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen']snom[/URL]
- [URL='https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen']Yealink[/URL]

|
[/TR]
[/TABLE]

[1]: https://de.wikipedia.org/wiki/VCard#Beispiele
[2]: https://github.com/blacksenator/carddav2fb/wiki/Konfiguration-f%C3%BCr-ein-oder-mehrere-Telefonb%C3%BCcher
[3]: https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten
[4]: https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7590/179_Maximale-Anzahl-Telefonbucheintrage-in-Telefonbuchern-der-FRITZ-Box/
[5]: https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern
[6]: https://avm.de/service/wissensdatenbank/dok/FRITZ-Box-7590/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/
[7]: https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern
[8]: https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten