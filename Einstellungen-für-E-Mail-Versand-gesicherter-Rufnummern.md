Um Rufnummern, die auf der FRITZ!Box ergänzt aber nicht im Upload enthalten sind zu sichern werden diese als VCF-Datei gesendet. Voraussetzung ist die Einstellung [`'forcedupload'`](https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben) '2' oder '1'.

Damit die E-Mail(s) gesendet werden können muss der Abschnitt `'replay'` konfiguriert werden. Erforderlich ist dazu sich beim E-Mail Provider über die Serverdaten zu informieren.

```
        'reply' => [                                                    // mandatory if you use "forcedupload" < 3 ! 
            'url'      => 'smtp.strato.de',
            'port'     => 587,                                          // alternativ 465
            'secure'   => 'tls',                                        // alternativ 'ssl'
            'user'     => 'fritzbox@anasco.de',                         // your sender email adress e.g. account
            'password' => 'Cs7V%lC)',
            'receiver' => 'knuffy@anasco.de',                           // your email adress to receive the secured contacts  
            'debug'    => 0,                                            // 0 = off (for production use)
                                                                        // 1 = client messages
                                                                        // 2 = client and server messages
        ],
```
