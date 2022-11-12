Wie man einen CRON-Job anlegt kann man [hier](https://wiki.ubuntuusers.de/Cron/) nachlesen. Empfehlenswert ist der [Crontab Generator](https://crontab-generator.org/), um korrekte Einträge zu erzeugen.

Nachfolgend eine Beispieleintrag mit dem carddav2fb jede Nacht um 4:00 Uhr "still" ausgeführt wird:
```
0 4 * * * /usr/bin/php /home/fritz/carddav2fb/carddav2fb run >/dev/null 2>&1
```
Wenn das System in der Lage ist [E-Mails zu versenden](https://tutorials-raspberrypi.de/vom-raspberry-pi-emails-versenden-moeglichkeiten/), dann kann der Eintrag entsprechend so geändert werden:
```
MAILTO="your.adress@domain.com"
0 4 * * * /usr/bin/php /home/fritz/carddav2fb/carddav2fb run
```

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)
