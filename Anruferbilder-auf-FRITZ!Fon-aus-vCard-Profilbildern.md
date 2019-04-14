Wenn die Profilbilder aus CardDAV-Kontakten als Anruferbilder in einem FRITZ!Fon C4 oder C5 angezeigt werden sollen, muss carddav2fb mit der Option `-i` ausgeführt werden. Die Bilder werden, sofern im JPEG-Format vorliegend, wenn möglich aus den vCards extrahiert und als [UID].jpg per ftp-Upload auf die FRITZ!Box übertragen. Die Dateinamen entsprechend der UID(UUID) der vCard auf dem CardDAV-Server.

Nachfolgende Einstellungen sind in der Konfigurationsdatei zu treffen:
1. Unter `'fritzbox'` `'fonpix'` wird der Pfad zu dem Verzeichnis angegeben, in welchem in der FRITZ!Box die Bilder gespeichert werden.
2. Unter `'phonebook'` `'imagepath'` wird der Pfad angegeben, welcher im Telefonbuch auf den Speicherort auf der FRITZ!Box verweist.

Der FRITZ!Box Benutzer muss alle Berechtigungen inkl. ftp-Access haben. Letzteres hat der TR-064 [Standard-Benutzer](https://github.com/BlackSenator/carddav2fb/wiki/Der-Standard-User-f%C3%BCr-passwortgesch%C3%BCtzten-Zugriff-auf-die-FRITZ!Box) `dslf-conf` nicht.

carddav2fb verwendet, anders als die FRITZ!Box GUI (siehe [hier](https://github.com/BlackSenator/carddav2fb/wiki/Dateinamen-und-Speicherort-von-Bildern)), als Dateinamen eine Kombination aus Unique ID und Unix-Zeitstempel: `[UID]-[TIMESTAMP].jpg`.
