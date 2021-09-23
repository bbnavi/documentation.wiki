Im Repository `/bbnavi/digitransit-ui` gibt es im Ordner `/static/assets/messages/` Dateien für jede Region.
bsp. für Angermünde `/static/assets/messages/bb-angermuende.json`.
Darin enthalten ist ein JSON der folgenden Art, welches den Inhalt des Header Banners steuert.

```
{
  "staticMessages": [
    {
      "content": {
        "en": [
          {
            "content": "Now available as native App!",
            "type": "heading"
          },
          {
            "content": "stadtnavi now is available as native app for your mobile phone. Test the",
            "type": "text"
          },
          {
            "type": "a",
            "content": "iOS",
            "href": "https://apps.apple.com/us/app/stadtnavi-herrenberg/id1573166501"
          },
          {
            "content": "or",
            "type": "text"
          },
          {
            "type": "a",
            "content": "Android",
            "href": "https://play.google.com/store/apps/details?id=de.stadtnavi.herrenberg"
          },
          {
            "content": "version of the app today and share your feedback with us.",
            "type": "text"
          }
        ],
        "de": [
          {
            "content": "Jetzt auch als App für Ihr Mobiltelefon verfügbar",
            "type": "heading"
          },
          {
            "content": "stadtnavi gibt es jetzt auch als native App für Ihr Mobiltelefon. Testen Sie die",
            "type": "text"
          },
          {
            "type": "a",
            "content": "iOS",
            "href": "https://apps.apple.com/us/app/stadtnavi-herrenberg/id1573166501"
          },
          {
            "content": "oder",
            "type": "text"
          },
          {
            "type": "a",
            "content": "Android",
            "href": "https://play.google.com/store/apps/details?id=de.stadtnavi.herrenberg"
          },
          {
            "content": "Version der App und teilen Sie uns Ihr Feedback mit.",
            "type": "text"
          }]
      },
      "type": "info",
      "id": "202106250848",
      "persistence": "repeat",
      "icon": "info"
    }
  ]
}
```

Damit diese Datei verarbeitet wird sind in der /app/configurations/config.bb_angermuende.js folgende Zeilen definiert:

```
const STATIC_MESSAGE_URL = process.env.STATIC_MESSAGE_URL || '/assets/messages/message.bb_angermuende.json';
2staticMessagesUrl: STATIC_MESSAGE_URL,
3messageBarAlerts: true,
```

Die Messages könnten also auch von einer externen URL aus geladen werden und besipielsweise über den SVA-Mainserver gesteuert werden (als Static Content) 