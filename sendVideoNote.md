Video note message.

```lua
sendVideoNote(chat_id, reply_to_message_id, video_note, thumb, duration, length, disable_notification, from_background, reply_markup)
```

Field|Type|Description  
-----|----|-----------  
`video_note` | inputFile | Video note to send
`thumb` | inputThumb | Video thumb, if available
`duration` | int32 | Duration of the video in seconds
`length` | int32 | Video width and height, should be positive and not greater than 640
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
