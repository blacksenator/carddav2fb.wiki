Welche Typen von Telefonnummern in welcher Reihenfolge im Telefonbuchkontakt erscheinen sollen, wird auch in der config.php festgelegt. Dabei entscheidet die Reihenfolge phoneTypes-Werte:

```PHP
'phoneTypes' => [
    'HOME'    => 'home',
    'CELL'    => 'mobile',
    'WORK'    => 'work',
    'MAIN'    => 'work',
    'FAX'     => 'fax_work',
    'default' => 'work',
],
```

Diese Reihenfolge führt dazu, dass erst (sofern vorhanden) alle Rufnummern mit 'home' (privat), dann alle 'mobil', danach alle 'work' (geschäftl.) und zuletzt alle 'fax_work' (FAX) gelistet werden.
Entsprechend wäre mit dieser Listung

```PHP
'phoneTypes' => [`
    'WORK'    => 'work',
    'FAX'     => 'fax_work'
    'HOME'    => 'home',
    'CELL'    => 'mobile',
    'MAIN'    => 'work',
    'default' => 'work',
],
```

die Reihefolge in den Kontakten: 'geschäftl.', 'Fax', 'privat' und 'mobil'.

Innerhalb der jeweiligen Telefontypen werden die Rufnummern aufsteigend sortiert. 

**Hinweis:**
Wenn [Rufnummern mit wildcards](https://github.com/blacksenator/carddav2fb/wiki/Rufnummern-mit-wildcards) konfiguriert wurde (`'wildcardNumber' => true`), dann werden diese (`'work'`) **immer(!)** an letzter Stelle aufgeführt, um zu verhindern, dass diese Nummer unabsichtlich im FRITZ!Fon ausgewählt und gewählt wird. 

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)