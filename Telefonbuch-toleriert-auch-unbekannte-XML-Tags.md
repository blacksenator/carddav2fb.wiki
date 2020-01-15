Ein Kontakteintrag im FRITZ!Box Telefonbuch hat folgenden minimal notwendigen Aufbau:

```
<?xml version="1.0"?>
<phonebooks>
    <phonebook owner="0" name="Telefonbuch">    <!-- oder: owner=[n+1] name=[BEZEICHNUNG] -->
        <contact>
            <person>
                <realName>[Name]</realName>
            </person>
            <telephony>
                <number id=[LFD] type=$type>[NUMMER]</number>
            </telephony>
        </contact>
        ...
    </phonebook>
</phonebooks>
```
Neben den weiteren XML-Tags, die man sich im heruntergeladenen Telefonbuch ansehen kann, können auch beliebige eigene Tags ergänzte werden.

Selbstverständlich können solche Tags von der FRITZ!Box selbst nicht verarbeitet werden - sind also im Telefonbuch nicht sichtbar, trotzdem bleiben solche Tags aus einem Upload erhalten und sind auch noch im anschließenden Download vorhanden.

**Carddav2fb** macht sich dies zunutze, um z.B. die UID (unique ID) der vCard mit `<carddav_uid></carddav_uid>` zu speichern. Diese Information wird u.a. verwendet, um eingebettet Links zu den Anruferbildern zu referenzieren.

[zurück](https://github.com/blacksenator/carddav2fb/wiki#fritzbox-know-how)
