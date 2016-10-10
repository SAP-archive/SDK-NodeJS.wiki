For a good migration from V1 to V2 json, you need to change some little things on your code.
We will see together what can change with the new version of the json:

Firstly, before you making: 

 ```javascript
var recastai = require('recastai')

var client = new recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)

client.textRequest(YOUR_TEXT, function(res, err) {
  if (err) {
    // Handle error
  } else if (res.intent() === YOUR_INTENT) {
    // Do your code...
  }
})
```

Now you need to use .then and not the callback, so make:

 ```javascript
var recastai = require('recastai')

var client = new recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)

client.textRequest(YOUR_TEXT)
  .then(function(res) {
    var intent = res.intent()

    if (intent.slug === YOUR_INTENT) {
      // Do your code...
    }
  }).catch(function(err) {
    // Handle error
  })
```

In the json V2, some changements are presents, but not really impacting your code through the SDK.

For a better comprehension of this changement, like intent was an array of string, but now it's an array of object, i will give you the Json v1 and the v2 for you can see all differences can impact your project.

The json v1: 

```json
{
  "source": "What is the weather in London tomorrow? And in Paris?",
  "intents": [
    "weather"
  ],
  "sentences": [
    {
      "source": "What is the weather in London tomorrow?",
      "type": "what",
      "action": "be",
      "Agent": "the weather in london",
      "polarity": "positive",
      "entities": {
        "location": [
          {
            "formated": "London, London, Greater London, England, United Kingdom",
            "lat": 51.5073509,
            "lng": -0.1277583,
            "raw": "London"
          }
        ],
        "datetime": [
          {
            "value": 1468231200,
            "raw": "tomorrow"
          }
        ]
      }
    },
    {
      "source": "And in Paris?",
      "type": "yes_no",
      "action": null,
      "agent": null,
      "polarity": "positive",
      "entities": {
        "location": [
          {
            "formated": "Paris, Paris, Île-de-France, France",
            "lat": 48.856614,
            "lng": 2.3522219,
            "raw": "Paris"
          }
        ]
      }
    }
  ],
  "language": "en",
  "version": "1.3.0",
  "timestamp": "2016-07-10T23:17:59+02:00",
  "status": 200
}
```

and the json v2 for the same sentence:

```json
{
  "uuid": "561c2c7e-bdf2-48b0-a196-a53a3854d44f",
  "source": "What is the weather in London tomorrow? And in Paris?",
  "intents": [
    {
      "slug": "weather",
      "confidence": 0.67
    }
  ],
  "act": "wh-query",
  "type": "desc:desc",
  "sentiment": "neutral",
  "entities": {
    "action":[
      {
        "agent": "the weather in London",
        "tense": "present",
        "raw": "is",
        "confidence": 0.89
      }
    ],
    "location": [
      {
        "formatted": "London, UK",
        "lat": 51.5073509,
        "lng": -0.1277583,
        "place": "ChIJdd4hrwug2EcRmSrV3Vo6llI",
        "type": "locality",
        "raw": "London",
        "confidence": 0.97
      },
      {
        "formatted": "Paris, France",
        "lat": 48.856614,
        "lng": 2.3522219,
        "place": "ChIJdd4hrwug2EcRmSrV3Vo6llI",
        "type": "locality",
        "raw": "Paris",
        "confidence": 0.83
      }
    ],
    "datetime": [
      {
  "Formatted": "Monday, 6th October 2106 at 00:00",
        "time": "2016-07-11T10:00:00+00:00",
        "chronology": "future",
        "raw": "tomorrow",
        "confidence": 0.95
      },
    ]
  },
  "language": "en",
  "version": "2.0.0",
  "timestamp": "2016-07-10T23:17:59+02:00",
  "status": 200
}
```