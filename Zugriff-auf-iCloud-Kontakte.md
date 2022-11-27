Für den Zugriff auf iCloud Kontakte sind folgende Voraussetzungen notwendig.

1. Eine **aktivierte 2FA** (Zwei-Faktor-Authorisierung) für iCloud 
2. Ein zusätzliches **anwendungsspezifisches Passwort**, um die 2FA für Drittsoftware zu umgehen. Das Passwort erstellt man wie folgt:
   * Melde dich bei der [Verwaltungsseite für deine Apple ID](https://appleid.apple.com) an
   * Im Bereich "Anmelden und Sicherheit" unter "Anwendungsspezifische Passwörter" mit Klick auf dem "+" ein neues Passwort erstellen. Es bietet sich z.B. die Bezeichnung "CardDAV" o.ä. an (wobei die Bezeichnung unwichtig ist). **ACHTUNG!** Das generiertes Passwort **sofort kopieren und sichern**, da man es sich nicht noch einmal anzeigen lassen kann! Einzige Alternative: Eintrag löschen und neu erstellen. Das Passwort ist nach meiner Erfahrung immer 16-stellig in Viererblöcken aus Kleinbuchstaben mit Bindestrich getrennt (`abcd-efgh-ijkl-mnop`).
   * Den weiteren Anweisungen auf dem Bildschirm folgen.
3. Man muss seine **DSID** (in anderen Quellen auch UUID - unique user identifier genannt), kennen bzw. herausfinden. Das ist der schwierigste Teil! Interessanterweise gibt es keine Apple Quelle (z.B. eine App oder in den Daten eines Apple-Device etc.), welches diese Information preis gibt. Auch die Suche im Web fördert nur spärliche Hinweise zu Tage. Es gibt aber zum Glück ein paar, wenn auch jedes Mal umständliche, Wege:
   * verhältnismäßig einfach findet die Credentials in [Cardbook](https://addons.thunderbird.net/de/thunderbird/addon/cardbook/) z.B. im Debug-Log. dieses Tool bietet sich sowieso für Windows-User als sehr sinnvolle Ergänzung an.
   * schon etwas umständlicher kann man die DSID mit Werkzeugen in Firefox beim Login auf [icloud.com](https://www.icloud.com) finden: Anwendungsmenü -> Weitere Werkzeuge -> Werkzeuge für Webentwickler -> Netzwerkanalyse
​   * dieses [Java-Tool](https://github.com/muhlba91/icloud/blob/master/groovy_java/gui-2.1.0.zip) war lange meine erste Wahl. Wenn auch für die Ermittlung der Kalender-URL (CalDAV) programmiert, lieferte es das Gesuchte. Inzwischen funktioniert es nun zum Beispiel für sämtliche IDs in unserer Familie nicht mehr. Ich nehme daher an, dass Apple in der Request-Response-Kaskade etwas verändert hat und die, inzwischen sieben Jahre alte Java-Applikation, das nicht mehr abdeckt. Dafür spricht auch, dass vor einiger Zeit auch in [Cardbook](https://addons.thunderbird.net/de/thunderbird/addon/cardbook/) dahingehend etwas verändert wurde.
   * last but not least habe ich irgendwo einmal diesen User-Hinweis (für Mac-User?) gelesen, mit dem ich jedoch nichts anfangen konnte: "Die UUID wird im Schlüsselbund (Keychain) angezeigt: Es gibt dort einen Eintrag mit dem Namen der AppleID und vom Typ 'application password' - darin steht unter 'Account' die UUID"
4. Die **Serveradresse** lautet entweder:
   * `https://p[nn]-contacts.icloud.com:443/[DSID]/carddavhome/card/` oder aber
   * `https://contacts.icloud.com:443/[DSID]/carddavhome/card/` was häufig auch funktioniert

[zurück](https://github.com/blacksenator/carddav2fb/wiki#carddav-server-specifics)