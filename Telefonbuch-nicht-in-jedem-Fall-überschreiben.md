Diese Version von carddav2fb bietet die Möglichkeit zu steuern, ob das Telefonbuch überschrieben werden soll oder evtl. neuere Einträge vorher rückgesichert werden sollen.

Im Abschnitt `[phonebook]` in der Konfigurationsdatei gibt es den Eintrag `[forcedupload]`. Damit kann der Upload wie folgt festgelegt werden:

* 'true' - das Telefonbuch wird einfach überschrieben (entspricht dem Verhalten der Ursprungsversion)
* 'false' - vor dem Upload wird überprüft, ob Rufnummern vorhanden sind, die im Upload nicht vorhanden sind. Trifft dies zu, wird zur Sicherung eine E-Mail mit den Daten als vcf-Datei versendet*. Bei dieser Einstellung ist es erforderlich, den Abschnitt [`'reply'`](https://github.com/BlackSenator/carddav2fb/wiki/Einstellungen-f%C3%BCr-E-Mail-Versand-gesicherter-Rufnummern) auszufüllen, um den E-Mail-Versand zu ermöglichen.

Sie können anschließend bequem - z.B. am Smartphone - die gesicherten Nummern Ihren Kontakten auf dem CardDAV-Server hinzufügen bzw. neu anlegen. Beim folgenden Upload sind diese dann mit enthalten.