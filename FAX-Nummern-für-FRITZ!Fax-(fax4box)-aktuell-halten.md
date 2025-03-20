Diese Version von **cardav2fb** ermöglicht es, nach dem Upload des Telefonbuches auf die FRITZ!Box, auch das Adressbuch für die Nutzung von FRITZ!Fax zu aktualisieren. FRITZ!Fax nutzt dazu FRITZ!adr, eine relativ alte Adressdatenbank, welche das dBASE III+ Format als Datenbank verwendet:

[![Mask][1]][2]

Zur Vorbereitung sollten bzw. müssen folgende Schritte erfolgen:
1. Übertragen Sie ggf. Daten aus dem bisher verwendeten FAX-Adressbuch in die Kontakte auf Ihrem CardDAV-Server.
2. Speichern Sie Ihr FAX-Adressbuch (FritzAdr.dbf) in einem zentralen Ordner, der sowohl von **carddav2fb**, als auch von FRITZ!fax erreichbar ist. Es bietet sich an, den Ordner `../FRITZ/mediabox` zu im (internen) oder ggf. `../[yourUSB_Stick]/FRITZ/mediabox` zu im (externen) Speicher der FRITZ!Box zu verwenden.
3. Löschen Sie die Dateien `FritzAdr.dbk` und `FritzAdr.mdx`.
4. Passen Sie in der Konfiguration die Zeile
```PHP
'fritzbox' => [
    ...
    'fritzadr' => '/FRITZ/mediabox'
    ...
```
oder ggf.
```PHP
'fritzbox' => [
    ...
    'fritzadr' => '/[YOURUSBSTICK]/FRITZ/mediabox'
    ...
```
an.

cardav2fb wird nun beim Upload des Telefonbuches auch das Adressbuch am angegeben Ort aktualisieren (überschreiben).

Beim ersten Aufruf von Fritz!adr werden sie evtl. darauf hingewiesen, dass der Index neu erstellt werden muss. Es handelt sich hierbei um die Dateien `FritzAdr.dbk` und `FritzAdr.mdx`, die passend zu den geänderten Daten neu aufgebaut werden müssen.

**Troubleshooting:**
Wenn Sie den Schritt 3 nicht durchgeführt haben bekommen Sie beim ersten Aufruf von Fritz!adr i.d.R. eine kryptische Fehlermeldung angezeigt. Ein erneuter Klick auf die Datei im Explorer startet das Programm und die Daten werden geladen.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)

[1]: https://github.com/blacksenator/fritzdbf/blob/master/assets/editing_record.jpg
[2]: https://github.com/blacksenator/fritzdbf/blob/master/README.md