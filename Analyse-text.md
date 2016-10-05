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

This module contains 4 classes, as follows:

* Client is the client allowing you to make requests.
* Response contains the response from [Recast.AI](https://recast.ai).
* Entity represents an entity of the response
* RecastError is the error returned by the module.

Don't hesitate to dive into the code, it's commented ;)