In der FRITZ!Box ist der Zugriff via TR-064 standardmäßig aktiviert. De-/Aktivierung erfolgt unter Heimnetz→Heimnetzübersicht im Reiter Netzwerkeinstellungen.

Zur Nutzung von TR-064 ist es empfohlen dafür eigens einen FRITZ!Box-Benutzter anzulegen (System→FRITZ!Box Benutzer). Ein TR-064-Client sollte dann nur mit diesem Benutzernamen und dessen Kennwort auf die FRITZ!Box zugreifen.

Die TR-064 locations (`<controlURL>`) und services (`<serviceId>`) mit [carddav2fb-Bezug](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/x_contactSCPD.pdf) sind direkt aufrufbar:
[tr64desc.xml](http://fritz.box:49000/tr64desc.xml)

und verweisen auf die enstsprechenden actions (`<action>`) und arguments (`<argument>`): [x_contactSCPD.xml](http://fritz.box:49000/x_contactSCPD.xml)

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)