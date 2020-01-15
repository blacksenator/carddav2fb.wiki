Wenn [Kurzwahlnummern](https://github.com/BlackSenator/carddav2fb/wiki/FRITZ!Box-Kurzwahlnummern-in-CardDAV-speichern) genutzt werden, kann kann **carddav2fb** ein [Hintergrundbild](https://github.com/BlackSenator/carddav2fb/wiki/Dateinamen-und-Speicherort-von-Bildern) mit der Zuordnung der Namen zu den Kurzwahltasten auf das FRITZ!Fon laden:

<img align="right" src="https://github.com/BlackSenator/carddav2fb/blob/master/assets/fritzfon.png">
Voraussetzungen:

* FRITZ!Fon C4, C5 oder C6
* Kurzwahlen aus dem Bereich **702 bis **709
* in der Konfiguration ist unter `'fritzbox'` `'fritzfons'` ein oder mehrere der interne Rufnummer(n) angegeben. Beispiel: `'fritzfons' => ['610', '613']`
* Einstellung im FRITZ!Fon: Einstellungen → Anzeige → Startbildschirme → Klassisch → Optionen → Hintergrundbild

Aus dem Kontaktnamen `<realName>` wird versucht, den vermeintlichen Vornamen zu erfassen. Das funktioniert, wenn der Name aus `[Nachname], [Vorname]` gebildet wird, ansonsten wird der Name unverändert übernommen. Zur besseren Lesbarkeit, werden nur die ersten 10 Zeichen verwendet.

Es besteht folgendes Feature: Statt des Vornamens kann als Alias die Vanity Nummer verwendet werden. Also statt "Herta" wird "Oma" verwendet, sofern im Vanity Feld z.B. "OMA" steht.
Voraussetzung ist, dass in der Konfiguration der Eintrag `'quickdial_alias' => true` gesetzt wird.

Darüber hinaus besteht die Möglichkeit nur dieses Hintergrundbild mit dem command `php carddav2fb background-image` aus dem aktuellen Telefonbuch zu erzeugen und auf das FRITZ!Fon zu übertragen.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#handling-features)