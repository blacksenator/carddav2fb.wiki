**cardDAV2fb** verwendet die Methode [**REPORT**](https://tools.ietf.org/html/rfc6352#section-8.1) zum Download von vCards vom CARDDAV-Server. Die CardDAV-Server verschiedener Anbieter geben jedoch die Methode **PROPFIND** vor (nicht konform mit [RFC6352](https://tools.ietf.org/html/rfc6352)).

Nach derzeitigem Stand sind/waren das:
* KeiroConnect
* NextCloud
* Synology
* T-Online

Die Konfiguration sollte daher wie folgt angepasst werden: `'server' => [method' => 'PROPFIND'];`

[zurück](https://github.com/blacksenator/carddav2fb/wiki#carddav-server-specifics)