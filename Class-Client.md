# Instantiation

The Client can be instantiated with a token and a language (both optional).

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

# Attributes

An instance of the Client class provides each of the following attributes:

| Attributes    | Type                                                              |
| -----------   | :-----------------------------------------------------------------|
| token         | String: the request token from the Recast.AI platform             |
| language      | String: the default language used to make the requests to the API |

# Methods

## Text Converse

textConverse(text, options = { token: YOUR_TOKEN, language: YOUR_LANGUAGE, conversationToken: YOUR_CONVERSATION_TOKEN, memory: YOUR_MEMORY, proxy: YOUR_PROXY_URL })

Please check [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot) to get more information on how to use this method.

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

client.textConverse(YOUR_TEXT, { conversationToken: YOUR_CONVERSATION_TOKEN, language: YOUR_LANGUAGE })
  .then(function(res) => {
    // Do your code
  }).catch(function(err) => {
    // Handle error
  })
```

__If a conversation_token is provided:__ Please check [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot) to get more information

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
