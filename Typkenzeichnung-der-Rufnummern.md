AVM verwendet für die Kennzeichnung der Rufnummern folgende Typen:

* "home" wird im Telefonbuch als **privat** dargestellt
* "mobile wird im Telefonbuch als **mobil** dargestellt
* "work" wird im Telefonbuch als **geschäftl.** dargestellt
* "fax_work" wird im Telefonbuch als **Fax** dargestellt
* "intern" wird im Telefonbuch als **intern** dargestellt (für carddav2fb irrelevant)

Alle anderen Kennzeichnungen oder Schreibweisen wie z.B. "default" oder "void" etc. werden im Telefonbuch als **sonstige** dargestellt.

Beispiel:
`<number type="work" quickdial="" vanity="" prio="0">57951575</number>`

Übliche Typen der CardDAV-Server sind "VOICE", "HOME", "WORK", "FAX", "CELL" oder auch "MAIN". Wenn also im Telefonbuch-Upload ein Rufnummer ungewollt als **sonstige** gekennzeichnet ist, muss die Umschlüsselung in der Konfiguration im Abschnitt `'phonetypes'` entsprechend ergänzt werden.