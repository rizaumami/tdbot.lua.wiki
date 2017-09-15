Sticker message.

```lua
sendSticker(chat_id, reply_to_message_id, sticker, width, height, disable_notification, from_background, reply_markup)
```

Field|Type|Description  
-----|----|-----------  
`sticker` | inputFile | Sticker to send
`thumb` | inputThumb | Sticker thumb, if available
`width` | int32 | Sticker width
`height` | int32 | Sticker height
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
