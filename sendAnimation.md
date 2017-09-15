Animation message.

```lua
sendAnimation(chat_id, reply_to_message_id, animation, width, height, caption, disable_notification, from_background, reply_markup, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`animation` | inputFile | Animation file to send
`thumb` | inputThumb | Animation thumb, if available
`duration` | int32 | Duration of the animation in seconds
`width` | int32 | Width of the animation, may be replaced by the server
`height` | int32 | Height of the animation, may be replaced by the server
`caption` | string | Animation caption, 0-200 characters
`chat_id` | int53 | Chat to send message
`reply_to_message_id` | int53 | Identifier of a message to reply to or 0
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works in secret chats 
`from_background` | Bool | Pass true, if the message is sent from background
`reply_markup` | ReplyMarkup | Bots only. Markup for replying to message

## Example

```lua
```

Response:

```js
```
