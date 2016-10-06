# Recast.AI - SDK Node.js

[logo]: https://github.com/RecastAI/SDK-NodeJs/blob/master/misc/logo-inline.png "Recast.AI"

![alt text][logo]

Recast.AI official SDK in Node.js

## Synospis

This module is a wrapper around the [Recast.AI](https://recast.ai) API, and allows you to:
* [build a bot](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot)
* [analyze your text](https://github.com/RecastAI/SDK-NodeJS/wiki/Analyse-text)

## Installation

```bash
npm install --save recastai
```
## Specs

### Classes

This module contains 5 classes, as follows:

* [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) is the client allowing you to make requests.
* [Conversation](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Conversation) wraps the response from a call to [Recast.AI](https://recast.ai) API with the textConverse Client method.
* [Response](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Response) wraps the response from a call to [Recast.AI](https://recast.ai) API with the textRequest or fileRequest Client methods. 
* [Entity](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Entity) represents an entity extracted from an input.
* [RecastError](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-RecastError) is the error returned by the module.

Don't hesitate to dive into the code, it's commented ;)
