Für den Zugriff auf iCloud Kontakte sind folgende Voraussetzungen notwendig.

1. Ein spezifisches Passwort, um die 2FA (Zwei-Faktor-Authorisierung) von Apple zu umgehen:
   * Melde dich bei der [Verwaltungsseite für deine Apple ID](https://appleid.apple.com) an
   * Im Bereich "Anmelden und Sicherheit" unter "Anwendungsspezifische Passwörter" mit Klick auf dem "+" ein neues Passwort erstellen. Es bietet sich z.B. die Bezeichnung "CardDAV" o.ä. an. **ACHTUNG! Das generiertes Passwort sofort kopieren und sichern - da man es sich nicht noch einmal anzeigen lassen kann!** Einzige Alternative: Eintrag löschen und neu erstellen.
   * Den weiteren Anweisungen auf dem Bildschirm folgen.
2. Man muss seine UUID (unique user identifier) kennen bzw. herausfinden. Interessanterweise gibt es keine Apple Quelle (z.B. eine App oder in den Daten eines Apple-Device etc.), welches diese Information preis gibt! Es gibt aber zum Glück ein paar andere Wege:
   * Mit diesem [Tool](https://github.com/muhlba91/icloud/blob/master/groovy_java/gui-2.1.0.zip) können die Credentials angezeigt werden (meine Empfehlung).
   * Man findet die Credentials auch in [Cardbook](https://addons.thunderbird.net/de/thunderbird/addon/cardbook/) z.B. im Debug-Log
   * Nach einen User-Hinweis: "Die UUID wird im Schlüsselbund (Keychain) angezeigt: Es gibt dort einen Eintrag mit dem Namen der AppleID und vom Typ 'application password' - darin steht unter 'Account' die UUID"
   * Last but not least kann man es in der Konsole von Firefox beim Login auf icloud.com finden.​
3. Die Serveradresse lautet: `https://contacts.icloud.com:443/[UUID]/carddavhome/card/`

[zurück](https://github.com/blacksenator/carddav2fb/wiki#carddav-server-specifics)