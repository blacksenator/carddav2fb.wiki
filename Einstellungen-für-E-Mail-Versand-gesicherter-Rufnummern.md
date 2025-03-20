Um Rufnummern, die auf der FRITZ!Box ergänzt aber nicht im Upload enthalten sind, zu sichern, können diese als VCF-Datei gesendet werden.

Voraussetzung ist die Einstellung [`'forcedupload'`](https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben) 'false' in der Konfigurationsdatei.

Damit die E-Mail(s) gesendet werden können muss der Abschnitt `'replay'` konfiguriert werden. Erforderlich ist dazu sich beim E-Mail Provider über die Serverdaten zu informieren.

```
'reply' => [                                    // mandatory if you use "forcedupload" < 3 ! 
    'url'      => 'smtp...',
    'port'     => 587,                          // alternativ 465
    'secure'   => 'tls',                        // alternativ 'ssl'
    'user'     => '[USER]',                     // your sender email adress e.g. account
    'password' => '[PASSWORD]',
    'receiver' => 'BlackSenator@github.com',    // your email adress to receive the secured contacts  
    'debug'    => 0,                            // 0 = off (for production use)
                                                // 1 = client messages
                                                // 2 = client and server messages
],
```
Die Einstellung `'debug'` sollte nur für einen ersten Test auf '1' - bzw. im Fehlerfall zur Identifikation der Ursache auf '2' gesetzt werden. Sie erhalten dann detailierte Informationen für jeden Versand bzw. Sendeversuch in der Konsole


[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)