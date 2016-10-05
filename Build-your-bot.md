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
    // get the next reply your bot can respond
    var reply = res.reply()

    console.log(reply)

    // Do your code
  }).catch(function(err) {
    // Handle error
  })
```

### ConverseToken

Each time you want to start a new conversation, just call textConverse without the optional converseToken parameter. In the response, you'll receive a new converseToken, corresponding to a fresh new conversation.

```javascript
client.textConverse('I live in Paris.')
   .then(function(res) {
     
   // get the converseToken
   var myConverseToken = res.converseToken
   
   // Do your code 
   }).catch(function(err) { 
    // handle the error  
   })
```

Then, you can pass it to the following textConverse calls to continue the previously started conversation and benefit from the informations already extracted.

```javascript
client.textConverse('What is the weather?', { converseToken: myConverseToken })
  .then(function(res) {

    // get the location variable set at the previous call of textConverse
    var location = res.getMemory('location')

  }).catch(function(err) {
    // handle the error 
  })
```

### Memory management

The Converse class provides a lot more attributes and methods - like static methods to help you manage the memory inside your conversations - documented [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Converse).

## Connect

Here is a list of our starter kits, to help you connect your bot to a channel:
* [Kik](https://github.com/RecastAI/bot-kik)
* [Slack](https://github.com/RecastAI/bot-slack)
* [Messenger](https://github.com/RecastAI/bot-messenger)
* [Microsoft Bot Connector](https://github.com/RecastAI/bot-microsoft-connector)

# More

For more informations, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.

You can also look at the code as it is commented ;-)