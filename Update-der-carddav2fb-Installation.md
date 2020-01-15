Um eine laufende Installation aktuell zu halten ist ein Update wie folgt möglich:
```
cd /your/path/to/carddav2fb
git pull https://github.com/blacksenator/carddav2fb
composer update --no-dev
```
Composer hakt meiner Beobachtung nach manchmal ein wenig. Dann hilft es die Datei `composer.lock` und das Verzeichnis `../vendor/` komplett zu löschen. Anschließend mit composer `install --no-dev` die verwendeten Bibliotheken komplett neu zu laden.

Anschließend muss die `config.example.php` gegen die bisherige `config.php` abgleichen und ggf. anpasst bzw. ergänzt werden. Dazu ist es ratsam die READ.ME zu lesen und ein Blick in dieses Wiki zu werfen.

Die config.php kann auch abweichend benannt sein. Sie wird dann mit dem [Argument](https://github.com/blacksenator/carddav2fb/wiki/Ausf%C3%BChren-von-carddav2fb:-Kommandos-und-Optionen-zum-Programmaufruf) `-c` aufgerufen:

`php carddav2fb run -c yourconf.php`

bzw.

`php carddav2fb run -c -i yourconf.php`

[zurück](https://github.com/blacksenator/carddav2fb/wiki#basics)