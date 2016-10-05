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