# How to migrate?

This new version contains quite a few changes, as it now integrates the [Bot Connector API](https://man.recast.ai), previously wrapped by the **recastai-botconnector** SDK. All the tools you need to create a bot, from connecting it to channels like Messenger or Slack to leverage the information contained in your user's input, are now one *npm install* away! 🤖

The SDK now reflects the architecture of [Recast.AI](https://recast.ai), with two different clients: *request* and *connect*.

## Request

This client contains everything previously available in the **recastai** SDK.

Before, you used to instantiate it like that:
```js
var recastai = require('recastai')

var client = recastai.Client('YOUR_REQUEST_TOKEN')
```

Now you have to do:
```js
var recastai = require('recastai').default

var client = new recastai.request('YOUR_REQUEST_TOKEN')
```

We have also changed the name of some methods, so they are more friendly and reflect best what they do:

| Before          | Now 🚀       |
| --------------- | ------------ |
| textRequest     | analyseText  |
| fileRequest     | analyseFile  |
| textConverse    | converseText |

Check [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Analyse-text) if you want more details on the **request** API, and [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Manage-your-conversation) if you're more interested in the **converse** API.

## Connect

This client is a wrapper around the [Bot Connector API](https://man.recast.ai), previously represented by the **recastai-botconnector** SDK (now deprecated).
It allows you to connect your bot to any channels you want, from Messenger to Slack or Kik.

Before, you used to instantiate it like that:
```js
var Bot = require('recastai-botconnector')

var myBot = new Bot({ botId: 'YOUR BOT ID', userSlug: 'YOUR USER SLUG', userToken: 'YOUR USER TOKEN' })
```

Now you can do it like that:
```js
var recastai = require('recastai').default

var myBot = new recastai.connect('YOUR_REQUEST_TOKEN')
```
You don't need the *botId* and the *userSlug* parameter anymore, and the *userToken* has been replaced by the *requestToken* of your bot, available in its settings.

We also made it easier to use, so now receiving a message on your bot and sending back a reply with **express** looks like:
```js
var express = require('express')
var bodyParser = require('body-parser')
var recastai = require('recastai').default

var connect = new recastai.connect('YOUR_TOKEN')

var app = express()

/* Server setup */
app.use(bodyParser.json())
app.post('/', function(req, res) {
  connect.handleMessage(req, res, onMessage)
})

function onMessage (message) {
  // Get the content of the message
  var content = message.content

  // Get the type of the message (text, picture,...)
  var type = message.type

  // Add a reply, and send it
  message.addReply([{ type: 'text', content: 'Hello, world' }])
  message.reply()
}
```

You can find more details on the functions and classes related to the **connect** API [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Receive-and-send-messages).