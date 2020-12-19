Die Funktion, beliebige CardDAV-Server mit der FRITZ!Box direkt zu synchronisieren, erfordert prinzipiell eine HTTPS-Verbindung.

Es gibt eine Lösung, wenn der Server im eigenen Netz steht, und man kein Zertifikat für dieses System erzeugen lassen kann bzw. will:

Die Anbindung muss mit einem Server-Namen bzw. IP erfolgen, welche die FRITZ!Box auch auflösen kann. Arbeitet die FRITZ!Box nicht als DHCP und DNS-Server, ist die IP-Adresse zu empfehlen. Die Tatsache, dass das Zertifikat selber signiert ist, stört in diesem Fall die FRITZ!Box nicht.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)