Welche Arten von Telefonnummern in welcher Reihenfolge im Telefonbuchkontakt erscheinen sollen, wird auch in der config.php festgelegt. Dabei entscheidet die Reihenfolge phoneTypes-Werte:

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

Führt dazu, dass erst (sofern vorhanden) alle 'home' (privat), alle 'mobil', alle 'work' (geschäftl.) und dann alle 'fax_work' (FAX) gelistet werden.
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

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)