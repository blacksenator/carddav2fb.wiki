# Welcome to my carddav2fb wiki!

**carddav2fb** (CardDAV to FRITZ!Box) is a PHP based CardDAV client to transfer your contacts from a CardDAV server as a telephone book to your FRITZ!Box. As a [cron job](https://github.com/BlackSenator/carddav2fb/wiki/CRON-Job-f%C3%BCr-regelm%C3%A4%C3%9Fige-Uploads-anlegen) on your Linux system you can keep your Fritz!Box phonebook entries synchronized with the contacts of your address book(s). 

The program is controlled via a [configuration file](https://github.com/blacksenator/carddav2fb/wiki#handling-features) (default: config.php) and [additional arguments](https://github.com/blacksenator/carddav2fb/wiki/Kommandos-und-Optionen-zum-Programmaufruf).

Here you find a collection of usefull hints. According to the fact that FRITZ!Box is a more or less a product usually used in German-speaking countries the following sites are **only in German** available.

## Basics
* [overview](https://github.com/blacksenator/carddav2fb/wiki/%C3%9Cbersicht)
* [execute](https://github.com/blacksenator/carddav2fb/wiki/Kommandos-und-Optionen-zum-Programmaufruf)
* [functional overview and comparison](https://github.com/blacksenator/carddav2fb/wiki/Funktionsvergleich-zur-CardDAV%E2%80%90Einbindung-in-der-FRITZ!Box)
* [additional features](https://github.com/blacksenator/carddav2fb/wiki/Zus%C3%A4tzliche-Funktionen)
* [update](https://github.com/BlackSenator/carddav2fb/wiki/Update-der-carddav2fb-Installation)

## Handling features
* phonebook features
  * [synchronization of more than one telephone book](https://github.com/blacksenator/carddav2fb/wiki/Konfiguration-f%C3%BCr-ein-oder-mehrere-Telefonb%C3%BCcher)
  * [image upload](https://github.com/BlackSenator/carddav2fb/wiki/Anruferbilder-auf-FRITZ!Fon-aus-vCard-Profilbildern)
  * [handling internal numbers](https://github.com/blacksenator/carddav2fb/wiki/FRITZ!Box-interne-Nummern-sichern)
  * [save phone numbers only availible on FRITZ!Box](https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-nicht-in-jedem-Fall-%C3%BCberschreiben)
* contact features
  * [phone number sorting order](https://github.com/BlackSenator/carddav2fb/wiki/Sortierung-der-Rufnummern-in-Telefonbuchkontakten)
  * [handling quick dial numbers](https://github.com/blacksenator/carddav2fb/wiki/FRITZ!Box-Kurzwahlnummern-sichern)
  * [handling vanity numbers](https://github.com/blacksenator/carddav2fb/wiki/FRITZ!Box-Vanity-Nummern-sichern)
  * [additional central number with wildcard](https://github.com/blacksenator/carddav2fb/wiki/Rufnummern-mit-wildcards)
* FRITZ!Fon features
  * [background image on FRITZ!Fon shows assignment of names to quickdial keys](https://github.com/BlackSenator/carddav2fb/wiki/Kurzwahl-Zuordnungen-als-Hintergrundbild-auf-FRITZ!Fon)
* other features
  * [simulcast update IP phone adress books](https://github.com/blacksenator/carddav2fb/wiki/Adressb%C3%BCcher-f%C3%BCr-IP-Telefone-aktuell-halten)
  * [simulcast update fax adress book](https://github.com/BlackSenator/carddav2fb/wiki/FAX-Nummern-f%C3%BCr-FRITZ!Fax-(fax4box)-aktuell-halten)
  * [email notification about overwriten contacts](https://github.com/blacksenator/carddav2fb/wiki/Einstellungen-f%C3%BCr-E-Mail-Versand-gesicherter-Rufnummern)

## Operation recommendations
* [cutomizing TR-064 access](https://github.com/BlackSenator/carddav2fb/wiki/Konfiguration-f%C3%BCr-TR-064-Zugriff-in-der-FRITZ!Box)
* [FRITZ!Box standard user](https://github.com/BlackSenator/carddav2fb/wiki/Der-Standard-User-f%C3%BCr-passwortgesch%C3%BCtzten-Zugriff-auf-die-FRITZ!Box)
* [location, file names of images and how to delete them](https://github.com/BlackSenator/carddav2fb/wiki/Dateinamen-und-Speicherort-von-Bildern)
* [additional tags in the phone book](https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-toleriert-auch-unbekannte-XML-Tags)
* [create a CRON job for regular uploads](https://github.com/BlackSenator/carddav2fb/wiki/CRON-Job-f%C3%BCr-regelm%C3%A4%C3%9Fige-Uploads-anlegen)

## CardDAV server specifics
* [general hints to download method](https://github.com/blacksenator/carddav2fb/wiki/Generelle-Hinweise-zur-Download-Methode)
* [access to iCloud contacts](https://github.com/BlackSenator/carddav2fb/wiki/Zugriff-auf-iCloud-Kontakte)
* [groups in iCloud contacts](https://github.com/blacksenator/carddav2fb/wiki/Gruppen-in-iCloud-Kontakten)
* [access to T-Online contacts](https://github.com/blacksenator/carddav2fb/wiki/Zugriff-auf-T-Online-Kontakte)

## Other selected FRITZ!Box know how
* [extract phonebook from settings file](https://github.com/BlackSenator/carddav2fb/wiki/Telefonbuch-aus-Datensicherung-extrahieren)
* [bind local CardDAV server without valid certificate](https://github.com/blacksenator/carddav2fb/wiki/CardDAV-Server-ohne-Zertifikat-im-eigenen-Netz-mit-FRITZ!Box-synchronisieren)
* [implement the FRITZ!Box SSL certificate](https://github.com/BlackSenator/carddav2fb/wiki/SSL-Zertifikat-der-FRITZ!Box-installieren)
* [CAPI in Windows registry](https://github.com/BlackSenator/carddav2fb/wiki/CAPI-in-der-Windows-Registry-aktivieren)
* [usage FRITZ!Fax via VPN](https://github.com/BlackSenator/carddav2fb/wiki/FRITZ!fax-%C3%BCber-VPN-Verbindung-nutzen)