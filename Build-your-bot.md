You can use the [Recast.AI](https://recast.ai) API to bring your bot to life !

Once you have created your bot on the [platform](https://recast.ai) and built your conversation flow in the 'build' tab of your bot's page, you can use this SDK to make it interact with the world.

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

### Conversation Token

Each time you want to start a new conversation, just call textConverse without the optional conversationToken parameter. In the response, you'll receive a new conversationToken, corresponding to a fresh new conversation.

#### Note that you can also pass your own conversationToken. It can be useful if you use a channel that already provides you unique conversation tokens.

```javascript
var myConversationToken = null

client.textConverse('I live in Paris.')
   .then(function(res) {
     
   // get the conversationToken
   myConversationToken = res.conversationToken
   
   // Do your code 
   }).catch(function(err) { 
    // handle the error  
   })
```

Then, you can pass it to the following textConverse calls to continue the previously started conversation and benefit from the informations already extracted.

```javascript
client.textConverse('What is the weather?', { conversationToken: myConversationToken })
  .then(function(res) {

    // get the location variable set at the previous call of textConverse
    var location = res.getMemory('location')

    // Do your code
  }).catch(function(err) {
    // handle the error 
  })
```

### Action

In the response you get from calling textConverse, you can access action objects as follows:

```javascript
client.textConverse("What's the weather in Paris?")
  .then(function(res) {

    // get the action from the response
    var action = res.action

    // or the next actions
    var actions = res.next_actions
   
    // if the action is done...
    if (action && action.done) {
      // ...make a call to a weather API
    }

  })
```

An action is a wrapper around the intent detected, and contains, along with a slug and a reply, a boolean called 'done' that you can use to check if the current action is complete or not (if there's a missing knowledge for example).

### Memory management

Each conversation has an attribute - called 'memory' - used to store the knowledges extracted from the input it receives.
For example, if your user starts the conversation by telling his name, and you need it later in the conversation, you don't need to ask it him again, it will be stored in the 'memory' object.

The Conversation class provides a lot more attributes and methods - like static methods to help you manage the memory inside your conversations - documented [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Conversation).

You can also start a conversation with a default memory by passing it as an optional parameter to text_converse.

## Connect

Here is a list of our starter kits, to help you connect your bot to a channel:
* [Kik](https://github.com/RecastAI/bot-kik)
* [Slack](https://github.com/RecastAI/bot-slack)
* [Messenger](https://github.com/RecastAI/bot-messenger)
* [Microsoft Bot Connector](https://github.com/RecastAI/bot-microsoft-connector)

# More

For more information, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.

You can also look at the code as it is commented ;-)