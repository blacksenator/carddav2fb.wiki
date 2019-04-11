Wie man einen CRON-Job anlegt kann man [hier](https://wiki.ubuntuusers.de/Cron/) nachlesen.

Nachfolgend eine Beispieleintrag mit dem carddav2fb jede Nacht um 4:00 Uhr ausgeführt wird:
```
0 4 * * * php /carddav2fb/carddav2fb.php run
````
