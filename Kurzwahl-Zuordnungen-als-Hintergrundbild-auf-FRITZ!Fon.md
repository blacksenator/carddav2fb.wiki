Wenn [Kurzwahlnummern](https://github.com/BlackSenator/carddav2fb/wiki/FRITZ!Box-Kurzwahlnummern-in-CardDAV-speichern) genutzt werden, kann kann carddav2fb ein [Hintergrundbild](https://github.com/BlackSenator/carddav2fb/wiki/Dateinamen-und-Speicherort-von-Bildern) mit der Zuordnung der Namen zu den Kurzwahltasten auf das FRITZ!Fon laden:

<img align="right" src="https://github.com/BlackSenator/carddav2fb/blob/master/assets/fritzfon.png">
Voraussetzungen:

* FRITZ!Fon C4 oder C5
* Kurzwahlen aus dem Bereich **701 bis **709
* in der Konfiguration ist unter `'fritzbox'` `'fritzfons'` ein oder mehrere der interne Rufnummer(n) angegeben. Beispiel: `'fritzfons' => ['610', '613']`
* Einstellung im FRITZ!Fon: Einstellungen → Anzeige → Startbildschirme → Klassisch → Optionen → Hintergrundbild

Darüber hinaus besteht die Möglichkeit nur dieses Bild mit dem command `php carddav2fb background-image` aus dem aktuellen Telefonbuch zu erzeugen und auf das FRITZ!Fon zu übertragen.