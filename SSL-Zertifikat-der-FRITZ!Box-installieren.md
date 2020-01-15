Hier ein Beispiel für Debian/Rasbian:

Zertifikat unter Internet->Freigaben->FRITZ!Box-Dienste herunterladen (boxcert.cer)

* `cd /`
* `mkdir temp`

boxcert.cer in /temp kopieren (z.B. mit WinSCP)

* `sudo mkdir /usr/local/share/ca-certificates/extra`
* `sudo cp boxcert.cer /usr/local/share/ca-certificates/extra/boxcert.crt`
* `sudo update-ca-certificates`

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)
