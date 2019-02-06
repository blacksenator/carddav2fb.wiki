Diese Version von carddav2fb bietet mehrere Möglichkeiten um zu steuern, ob das Telefonbuch überschrieben werden soll oder evtl. neuere Einträge vorher rückgesichert werden sollen.

Im Abschnitt `[phonebook]` in der Konfigurationsdatei gibt es den Eintrag `[forcedupload]`. Damit kann der Upload wie folgt festgelegt werden:

* '3' - das Telefonbuch wird einfach überschrieben (entspricht dem Verhalten der Ursprungsversion)
* '2' - vor dem Upload wird überprüft, ob Rufnummern vorhanden sind, die im Upload nicht vorhanden sind. Trifft dies zu, wird zur Sicherung eine E-Mail mit den Daten als vcf-Datei versendet*. Bei dieser Einstellung ist es erforderlich, den Abschnitt [`'reply'`](https://github.com/BlackSenator/carddav2fb/wiki/Einstellungen-f%C3%BCr-E-Mail-Versand-gesicherter-Rufnummern) auszufüllen, um den E-Mail-Versand zu ermöglichen.
* '1' - gleiches Verhalten wie mit '2', jedoch wird der Download von Daten vom CardDAV-Servern unterlassen, wenn die letzte Änderung dort älter ist als auf der Fritz!Box. Auf hier ist unbedingt der Abschnitt [`'reply'`](https://github.com/BlackSenator/carddav2fb/wiki/Einstellungen-f%C3%BCr-E-Mail-Versand-gesicherter-Rufnummern) auszufüllen

* sie können anschließend bequem - z.B. am Smartphone - die gesicherten Nummern Ihren Kontakten auf dem CardDAV-Server hinzufügen bzw. neu anlegen. Beim folgenden Upload sind diese dann wieder mit enthalten.