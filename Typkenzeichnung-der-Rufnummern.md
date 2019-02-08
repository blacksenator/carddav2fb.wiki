AVM verwendet für die Kennzeichnung der Rufnummern folgende Typen:

* "home" wird im Telefonbuch als **privat** dargestellt
* "mobile wird im Telefonbuch als **mobil** dargestellt
* "work" wird im Telefonbuch als **geschäftl.** dargestellt
* "fax_work" wird im Telefonbuch als **Fax** dargestellt
* "intern" wird im Telefonbuch als **intern** dargestellt (für carddav2fb irrelevant)

Alle anderen Kennzeichnungen oder Schreibweisen werden im Telefonbuch als **sonstige** dargestellt.

Übliche Typen der CardDAV-Server sind "VOICE", "HOME", "WORK", "FAX", "CELL" oder auch "MAIN". Die notwendige Umschlüsselung wird entsprechend in der Konfiguration definiert:
```
'phoneTypes' => [
    'HOME'    => 'home',
    'CELL'    => 'mobile',
    'WORK'    => 'work',
    'MAIN'    => 'work',
    'FAX'     => 'fax_work',
],
```

Unbekannte Werte (ohne Angabe einer Umschlüsselung) werden von carddav2fb mit dem Typ "default" versehen. Wenn also im Telefonbuch-Upload ein Rufnummer ungewollt als **sonstige** gekennzeichnet ist, muss die Umschlüsselung in der Konfiguration im Abschnitt `'phoneTypes'` entsprechend ergänzt werden.