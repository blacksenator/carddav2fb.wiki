carddav2fb Update

Um eine laufende Installation aktuelle zu halten ist wie folgt ein Update möglich:
```
cd /your/path/to/carddav2fb
rm composer.lock
git pull https://github.com/BlackSenator/carddav2fb
composer install
```
Anschließend sollten Sie die config.example.php gegen Ihre config.php abgleichen und ggf. anpasst bzw. ergänzt werden. Dazu ist es ratsam die READ.ME zu lesen und ein Blick in dieses Wiki zu werfen.

Die config.php kann auch abweichend benannt sein. Sie wird dann mit dem Kommando `-c` aufgerufen:

`php carddav2fb.php run -c yourconf.php`

bzw.

`php carddav2fb.php run -c -i yourconf.php`