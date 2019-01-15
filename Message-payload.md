This page references all the messages formats you can send with the Connect API.

Buttons can either be:
* **postback**: the basic type, once the button is tapped, the value is sent as a payload incoming message.
* **web_url**: when this button is tapped, the Url in the value field is loaded.
* **phone_number**: when this button is tapped, the phone number in the value field is called

You can find more information [here](https://cai.tools.sap/docs/api-reference).
## Payloads

Here's the list of the different payloads you can send. Every payloads work with every channels, even if a carousel will look better on a channel like Messenger than on a SMS-based channel like Twilio or Callr.

### Text

```js
{
  type: 'text',
  content: 'MY_TEXT',
}
```

### Picture

```js
{
  type: 'picture',
  content: 'IMAGE_URL',
}
```

### Video

```js
{
  type: 'video',
  content: 'VIDEO_URL',
}
```

### Quick Replies

```js
{
  type: 'quickReplies',
  content: {
    title: 'TITLE',
    buttons: [
      {
        title: 'BUTTON_1_TITLE',
        value: 'BUTTON_1_VALUE',
      }, {
        title: 'BUTTON_2_TITLE',
        value: 'BUTTON_2_VALUE',
      }
    ]
  }
}
```

### List
```js
{
  type: 'list',
  content: {
    elements: [
      {
        title: 'ELEM_1_TITLE',
        imageUrl: 'IMAGE_URL',
        subtitle: 'ELEM_1_SUBTITLE',
        buttons: [
          {
            title: 'BUTTON_1_TITLE',
            value: 'BUTTON_1_VALUE',
            type: 'BUTTON_TYPE',
          }
        ]
      }
    ],
    buttons: [
      {
        title: 'BUTTON_1_TITLE',
        value: 'BUTTON_1_VALUE',
        type: 'BUTTON_TYPE',
      }
    ]
  }
}
```

### Card

```js
{
  type: 'card',
  content: {
    title: 'CARD_TITLE',
    subtitle: 'CARD_SUBTITLE',
    imageUrl: 'IMAGE_URL',
    buttons: [
      {
        title: 'BUTTON_TITLE',
        type: 'BUTTON_TYPE', // See Facebook Messenger button formats
        value: 'BUTTON_VALUE',
      }
    ],
  },
}
```

### Carousel

```js
{
  type: 'carousel',
  content: [
    {
      title: 'CARD_1_TITLE',
      imageUrl: 'IMAGE_URL',
      buttons: [
        {
          title: 'BUTTON_1_TITLE',
          value: 'BUTTON_1_VALUE',
          type: 'BUTTON_1_TYPE', 
        }  
      ]
    }
  ],
}
```