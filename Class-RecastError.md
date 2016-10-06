# Instantiation

A RecastError class is thrown when receiving an non-200 response from Recast.AI by the textConverse, textRequest and fileRequest [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) methods. This error can also be thrown by the static methods set_memory, reset_memory, and reset_conversation of the Conversation methods.

As it inherits from Error, it implements the default Error methods.