Wenn die Profilbilder aus CardDAV-Kontakten als Anruferbilder in einem FRITZ!Fon C4, C5 oder C6 angezeigt werden sollen, muss **carddav2fb** mit der Option `-i` ausgeführt werden. Die Bilder werden, als *.jpg per ftp-Upload auf die FRITZ!Box übertragen.

Folgende Voraussetzungen müssen erfüllt sein:
1. Die Profilbilder liegen auf dem CardDAV-Server im JPEG- oder PNG-Format vor
2. Die Bilder sind entweder in der vCard eingebettet oder auf dem gleichen Server liegend verlinkt.

Nachfolgende Einstellungen sind in der Konfigurationsdatei zu treffen:
1. Unter `'fritzbox'` `'fonpix'` wird der Pfad zu dem Verzeichnis angegeben, in welchem in der FRITZ!Box die Bilder gespeichert werden. Entweder im internen Speicher der FRITZ!Box oder auf einem angeschlossenen USB-Stick.
2. Unter `'phonebook'` `'imagepath'` wird der Pfad angegeben, welcher im Telefonbuch auf den Speicherort auf der FRITZ!Box verweist.

```PHP
'fritzbox' => [
    ...
    'fonpix'   => '/FRITZ/fonpix',      // the storage for uploading images
    ...
    ],
'phonebook' => [
    ...
    'imagepath'    => 'file:///var/InternerSpeicher/FRITZ/fonpix/',
    ...
    ],
```
oder auf dem USB-Stick
```PHP
'fritzbox' => [
    ...
    'fonpix'   => '/YOURUSBSTICKNAME/FRITZ/fonpix',      // the storage for uploading images
    ...
    ],
'phonebook' => [
    ...
    'imagepath'    => 'file:///var/InternerSpeicher/YOURUSBSTICKNAME/FRITZ/fonpix/',
    ...
    ],
```
Unbedingt die `/` in den Pfadangaben beachten!

Der FRITZ!Box Benutzer muss alle Berechtigungen inkl. ftp-Access haben. Letzteres hat der TR-064 [Standard-Benutzer](https://github.com/BlackSenator/carddav2fb/wiki/Der-Standard-User-f%C3%BCr-passwortgesch%C3%BCtzten-Zugriff-auf-die-FRITZ!Box) `dslf-conf` nicht.

**carddav2fb** verwendet, anders als die FRITZ!Box GUI (siehe [hier](https://github.com/BlackSenator/carddav2fb/wiki/Dateinamen-und-Speicherort-von-Bildern)), als Dateinamen eine Kombination aus Unique ID und Unix-Zeitstempel: `[UID]-[TIMESTAMP].jpg`.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)