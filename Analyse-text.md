You can use the [Recast.AI](https://recast.ai) API to analyse your text or your audio file, and extract useful informations from it.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) instance, as showed in the [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client).

#### ES5
```javascript
var recastai = require('recastai')

var client = new recastai.Client(YOUR_TEXT, YOUR_LANGUAGE)
```

#### ES6
```javascript
import { Client } from 'recastai'

const client = new Client(YOUR_TEXT, YOUR_LANGUAGE)
```

## Text analyse

Use the textRequest method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Response) object containing the enriched entities extracted from your text, the intents detected and some more useful informations (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Response)).

Please note that the length of the text is limited to 256 chars by call.

```javascript
client.textRequest(YOUR_TEXT)
  .then(function(res) {
    // get the intent detected
    var intent = res.intent()
   
    // get all the location entities extracted from your text
    var locations = res.all('location')

    // Do your code
  }).catch(function(err) {
    // Handle error
  })
```

## Audio analyse

Use the fileRequest method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Response) object containing the enriched entities extracted from your audio file, the intents detected and some more useful informations (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Response)).

Please note that the length of the audio is limited to 10 seconds by call.

```javascript
client.fileRequest(YOUR_FILE_REQUEST)
  .then(function(res) {
    // get the intent detected
    var intent = res.intent()
   
    // get all the location entities extracted from your text
    var locations = res.all('location')

    // Do your code
  }).catch(function(err) {
    // Handle error
  })
```

# More

For more informations, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.
You can also look at the code as it is commented ;-)