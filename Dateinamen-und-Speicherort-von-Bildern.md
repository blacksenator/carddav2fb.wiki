Werden über die GUI der FRITZ!Box Bilder gespeichert - also [Anruferbilder](https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern) oder [Hintergrundbilder](https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon) für Telefongeräte, dann wird als Dateiname der Unix-Zeitstempel und mit Strich verbunden ein fortlaufende(?) Nummer vergeben: `[TIMESTAMP]-[n].jpg`

Das folgende Beispiel `1554027236-1.jpg` ergibt bei [Umrechnung](https://www.unixtime.de/) von `1554027236`: den 31.03.2019 - 12:13:56

* Anruferbilder werden in folgendem Verzeichnis gespeichert: `\\Fritz-nas\fritz.nas\[YOUR_USBSTICK]\FRITZ\fonpix`
* Hintergrundbilder werden in diesem internen Verzeichnis gespeichert: `\\Fritz-nas\fritz.nas\FRITZ\fonpix`

Leider führt - z.B. die Auswahl eines Bildes welches nicht JPEG codiert ist - dazu, dass eine Null-Byte Datei an den o.g. Speicherorten erzeugt wird. Während diese und andere Dateileichen auf dem USB-Speicher problemlos gelöscht werden können, funktioniert das im internen Speicher nicht!

Es gibt für den internen Speicher jedoch folgenden Workaround:
1. Verbinden Sie Sich per ftp (Port 21) über [WinSCP](https://winscp.net/eng/docs/lang:de) mit der FRITZ!Box. User und Passwort des FRITZ!Box-Benutzers z.B. "ftpuser". Der FRITZ!Box-Benutzer braucht Zugriffsrechte lesend/schreibend zu NAS-Inhalten der o.g. Verzeichnisse.
2. Evtl. zu sichernde Dateien lokal speichern.
3. Die mit Fehlermeldung angelegten oder unverknüpften Bilder in `../fritz.nas/FRITZ/fonpix/` sind so einfach nicht löschbar.
Dazu müssen erst die Schreib-/Leserechte für den Ordner und der darin befindlichen JPEGs von "rwxr-xr-x" auf "rwxrwxrwx" geändert werden (Rechtsklick auf den Ordner und im Kontextmenü "Eigenschaften" auswählen. Darin die Rechte auswählen und "Gruppe, Eigentümer und Rechte rekursiv setzen" wählen).
4. Dann löschen des Ordners `../fritz.nas/FRITZ/fonpix/`
5. Löschen der Datei `../fritz.nas/FRITZ/mediabox/fritznasdb_part.db3` (geht auch unter Windows)
6. In der FRITZ!Box unter Heimnetz→Speicher (NAS)→Datei-Index für internen Speicher neu erstellen (erzeugt eine aktuelle `fritznasdb_part.db3` neu.
Das Verzeichnis `../fritz.nas/FRITZ/fonpix/` legt die Fritz!Box beim nächsten Vorgang zum Speichern von Bildern an.