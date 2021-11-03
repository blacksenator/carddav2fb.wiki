FRITZ!Box Modelle mit ausreichendem internen Speicher (>= 128 MB ?) erlauben laut AVM Onlinehilfe das Speichern von Anruferbildern (Liste s.u. - möglicherweise nicht vollständig).

Durchgängig wird empfohlen maximal **150** Bilder in der Größe von **240x320 Pixel** zu speichern. Tatsächlich beträgt die Größe der via GUI hochgeladenen Bilder **480x506 Pixel**. Große Bilder werden bei Upload via GUI entsprechend verkleinert. In der Vergangenheit wurde (für ältere Modelle < 256 MB) vorausgesetzt, dass zur Speicherung einen zusätzlichen USB-Speicher zu verwenden ist.

Werden über die GUI der FRITZ!Box Bilder gespeichert - also [Anruferbilder](https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern) oder [Hintergrundbilder](https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon) für Telefongeräte, dann wird als Dateiname der Unix-Zeitstempel und mit Strich verbunden eine fortlaufende(?) Nummer vergeben: `[TIMESTAMP]-[n].jpg`

Das folgende Beispiel `1554027236-1.jpg` ergibt bei [Umrechnung](https://www.unixtime.de/) von `1554027236`: den 31.03.2019 - 12:13:56

* Anruferbilder werden in folgendem Verzeichnis gespeichert: `\\Fritz-nas\fritz.nas\[YOUR_USBSTICK]\FRITZ\fonpix`. FRITZ!Boxen mit internem Speicher >= 512 MB erlauben das Speichern auch ohne USB-Stick. Dann wird das gleiche Verzeichnis wie nachfolgend verwendet:
* Hintergrundbilder werden in diesem internen Verzeichnis gespeichert: `\\Fritz-nas\fritz.nas\FRITZ\fonpix`

Leider führt - z.B. die Auswahl eines Bildes, welches nicht JPEG codiert ist - dazu, dass eine Null-Byte Datei an den o.g. Speicherorten erzeugt wird. Während diese und andere Dateileichen auf dem USB-Speicher problemlos gelöscht werden können, funktioniert das im internen Speicher nicht!

Es gibt für den internen Speicher jedoch folgenden Workaround:
1. Verbinden Sie Sich per ftp (Port 21) über [WinSCP](https://winscp.net/eng/docs/lang:de) mit der FRITZ!Box. User und Passwort des FRITZ!Box-Benutzers z.B. "ftpuser". Der FRITZ!Box-Benutzer braucht Zugriffsrechte lesend/schreibend zu NAS-Inhalten der o.g. Verzeichnisse.
2. Evtl. zu sichernde Dateien lokal speichern.
3. Die mit Fehlermeldung angelegten oder unverknüpften Bilder in `../fritz.nas/FRITZ/fonpix/` sind so einfach nicht löschbar.
Dazu müssen erst die Schreib-/Leserechte für den Ordner und der darin befindlichen JPEGs von "rwxr-xr-x" auf "rwxrwxrwx" geändert werden (Rechtsklick auf den Ordner und im Kontextmenü "Eigenschaften" auswählen. Darin die Rechte auswählen und "Gruppe, Eigentümer und Rechte rekursiv setzen" wählen).
4. Dann löschen des Ordners `../fritz.nas/FRITZ/fonpix/`
5. Löschen der Datei `../fritz.nas/FRITZ/mediabox/fritznasdb_part.db3` (geht auch unter Windows)
6. In der FRITZ!Box unter Heimnetz→Speicher (NAS)→Datei-Index für internen Speicher neu erstellen (erzeugt eine aktuelle `fritznasdb_part.db3` neu.
Das Verzeichnis `../fritz.nas/FRITZ/fonpix/` legt die Fritz!Box beim nächsten Vorgang zum Speichern von Bildern an.

### Liste der FRITZ!Boxen:
|Modell|[intener Speicher](https://boxmatrix.info/wiki/FRITZ!Box-Family)|
|:-----|----------------:|
|[7590](https://avm.de/service/fritzbox/fritzbox-7590/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[7583](https://avm.de/service/fritzbox/fritzbox-7583/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[7582](https://avm.de/service/fritzbox/fritzbox-7582/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[7580](https://avm.de/service/fritzbox/fritzbox-7580/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[7560](https://avm.de/service/fritzbox/fritzbox-7560/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           265 MB|
|[7530](https://avm.de/service/fritzbox/fritzbox-7530/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           256 MB|
|[7520](https://avm.de/service/fritzbox/fritzbox-7520/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           256 MB|
|[7490](https://avm.de/service/fritzbox/fritzbox-7490/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[7430](https://avm.de/service/fritzbox/fritzbox-7430/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           128 MB|
|[7390](https://avm.de/service/fritzbox/fritzbox-7390/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           128 MB|
|[6890](https://avm.de/service/fritzbox/fritzbox-6890-lte/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           512 MB|
|[6842](https://avm.de/service/fritzbox/fritzbox-6842-lte/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           128 MB|
|[6840](https://avm.de/service/fritzbox/fritzbox-6840-lte/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           128 MB|
|[6660](https://avm.de/service/fritzbox/fritzbox-6660-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|             4 GB|
|[6591](https://avm.de/service/fritzbox/fritzbox-6591-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|             4 GB|
|[6590](https://avm.de/service/fritzbox/fritzbox-6590-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|             4 GB|
|[6490](https://avm.de/service/fritzbox/fritzbox-6490-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|             2 GB|
|[6430](https://avm.de/service/fritzbox/fritzbox-6430-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           128 MB|
|[5491](https://avm.de/service/fritzbox/fritzbox-6591-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           256 MB|
|[5490](https://avm.de/service/fritzbox/fritzbox-6591-cable/wissensdatenbank/publication/show/300_Hintergrund-und-Anruferbilder-in-FRITZ-Fon-einrichten/)|           256 MB|

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)