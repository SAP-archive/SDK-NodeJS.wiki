You can use the [Recast.AI](https://recast.ai) API to bring your bot to life !

Once you have created your bot on the [platform](https://recast.ai) and build your conversation flow in the 'build' tab of your bot's page, you can use this SDK to make it interact with the world.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) instance, as showed in [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client).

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

## Converse

You can then interact with it using the textConverse method, as follows:

```javascript
client.textConverse(YOUR_TEXT)
  .then(function(res) {
    // Do your code

    
  }).catch(function(err) {
    // Handle error
  })
```

#### ConverseToken

// blabla on the converseToken

## Connect

Here is a list of our starter kits, to help you connect your bot to a channel:
* [Kik](https://github.com/RecastAI/bot-kik)
* [Slack](https://github.com/RecastAI/bot-slack)
* [Messenger](https://github.com/RecastAI/bot-messenger)
* [Microsoft Bot Connector](https://github.com/RecastAI/bot-microsoft-connector)

# More

For more informations, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.
You can also look at the code as it is commented ;-)