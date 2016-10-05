## Usage

### ES5
```javascript
var recastai = require('recastai')

var client = new recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)

client.textRequest(YOUR_TEXT)
  .then(function(res) {
    var intent = res.intent()

    if (intent.slug === YOUR_INTENT) {
      // Do your code
    }
  }).catch(function(err) {
    // Handle error
  })
```
### ES6
```javascript
import { Client } from 'recastai'

const client = new Client(YOUR_TOKEN, YOUR_LANGUAGE)

client.textRequest(YOUR_TEXT)
  .then((res) => {
    const intent = res.intent()

    if (intent.slug === YOUR_INTENT) {
      // Do your code
    }
  }).catch((err) => {
    // Handle error
  })
```



## Specs

### Classes

This module contains 5 classes, as follows:

* Client is the client allowing you to make requests.
* Converse contains the response from [Recast.AI](https://recast.ai) on /converse
* Response contains the response from [Recast.AI](https://recast.ai) on /request
* Entity represents an entity of the response
* RecastError is the error returned by the module.

Don't hesitate to dive into the code, it's commented ;)

## class Client
The Client can be instanciated with a token and a language (both optional).

```javascript
var client = new recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)
```

__Your tokens:__

[token]: https://github.com/RecastAI/SDK-NodeJs/blob/master/misc/recast-ai-tokens.png "Tokens"

![alt text][token]

*Copy paste your request access token from your bot's settings.*

__Your language__
```javascript
var client = new recastai.Client(YOUR_TOKEN, 'en')
```
*The language is a lowercase 639-1 isocode.*

## Text Converse

textConverse(text, options = { converseToken: YOUR_CONVERSE_TOKEN, token: YOUR_TOKEN, language: YOUR_LANGUAGE, proxy: YOUR_PROXY_URL })

To continue a conversation, pass the converseToken in the options of the method.

If you pass a token or a language in the options parameter, it will override your default client language or token.
You can pass a proxy url in the options if needed.

```javascript
client.textConverse(YOUR_TEXT)
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

```javascript
// With optional parameters

client.textConverse(YOUR_TEXT, { converseToken: YOUR_CONVERSE_TOKEN })
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.


## Text Request

textRequest(text, options = { token: YOUR_TOKEN, language: YOUR_LANGUAGE, proxy: YOUR_PROXY_URL })

If you pass a token or a language in the options parameter, it will override your default client language or token.
You can pass a proxy url in the options if needed.

```javascript
client.textRequest(YOUR_TEXT)
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

```javascript
// With optional parameters

client.textRequest(YOUR_TOKEN, { language: YOUR_LANGUAGE })
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.
## File Request

fileRequest(file, options = { token: YOUR_TOKEN, language: YOUR_LANGUAGE, proxy: YOUR_PROXY_URL })

If you pass a token or a language in the options parameter, it will override your default client language or token.
You can pass a proxy url in the options if needed.

__file format: .wav__

```javascript
client.fileRequest('myFile.wav')
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

```javascript
// With optional parameters

client.fileRequest('myFile.wav', { token: YOUR_TOKEN, language: YOUR_LANGUAGE })
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

__If a language is provided:__
Your bot's primary language is used for processing as we do not provide language detection for speech.

__If no language is provided:__
The language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used

## class Converse

An instance of Converse is generated after a call to textConverse

### Get the first reply

| Method        | Params | Return                    |
| ------------- |:------:| :-------------------------|
| reply()       |        | String: the first reply    |

```javascript
client.textConverse(YOUR_TEXT)
  .then(function(res) {

    var reply = res.reply()

    console.log(reply)

  })
```

### Join all the replies

| Method          | Params         | Return                            |
| --------------- |:--------------:| :---------------------------------|
| joinedReplies() | sep: String    | String: the replies concatenated  |

If there is no sep parameter provided, the replies will be joined with a space.

```javascript
client.textConverse(YOUR_TEXT)
  .then(function(res) {

    var replyJoinedBySpace = res.joinedReplies()

    var replyJoinedByNewline = res.joinedReplies('\n')

    // Do your code

  })
```

### Get the memory

| Method          | Params         | Return                           |
| --------------- |:--------------:| :-------------------------------------|
| getMemory()     | key: String    | object: the memory of the onversation                |

If there is no key parameter provided, the entire memory is returned

```javascript
client.textConverse(YOUR_TEXT)
  .then(function(res) {

    var city = res.getMemory('city')

    if (city.value === 'Paris') {
      // Do your code
    }

  })
```

### Attributes

Each of the following methods corresponds to a Converse attribute

| Attributes    | Type                                                |
| -----------   | :---------------------------------------------------|
| raw           | String: the raw unparsed json response              |
| source        | String: the user input                              |
| replies       | Array[String]: all the replies                      |
| action        | Object: the action of the response                  |
| next_action   | Object: the next_action of the response             |
| memory        | Object: the memory of the conversation              |
| entities      | Array[Entity]: the array of entities                |
| intents       | Array[object]: all the matched intents              |
| converseToken | String: the conversation token                      |
| language      | String: the language of the input                   |
| timestamp     | String: the timestamp at the end of the processing  |
| status        | String: the status of the response                  |

## Static methods

The Converse class provides three static methods

## setMemory

setMemory(token, converse_token, { key: {value} })

This method allows you to modify the memory of a conversation.
Please note that you can only set value whose key exists in your conversation on the platform.

```javascript
// Example to set a city object in the memory
Converse.setMemory(YOUR_TOKEN, YOUR_CONVERSE_TOKEN, { city: { value: 'Paris' } })

// Example to set an ingredient object in the memory
Converse.setMemory(YOUR_TOKEN, YOUR_CONVERSE_TOKEN, {
  ingredient: {
    value: 'asparagus',
    type: 'vegetable',
    season: 'spring',
  }
})

```

## resetMemory

resetMemory(token, converse_token, key)

This method allows you to reset a specific field in the memory of a conversation.

```javascript
// Example to reset the city object in memory
Converse.resetMemory(YOUR_TOKEN, YOUR_CONVERSE_TOKEN, 'city')
```

## resetConversation

resetConversation(token, converse_token)

This method allows you to reset the entire memory of a conversation.

```javascript
// Reset the conversation
Converse.resetConversation(YOUR_TOKEN, YOUR_CONVERSE_TOKEN)
```

