Audio message.

```lua
sendAudio(chat_id, reply_to_message_id, audio, duration, title, performer, caption, disable_notification, from_background, reply_markup)
```

Field|Type|Description  
-----|----|----------- 
`audio` | inputFile | Audio file to send
`album_cover_thumb` | inputThumb | Thumb of the album's cover, if available
`duration` | int32 | Duration of the audio in seconds, may be replaced by the server
`title` | string | Title of the audio, 0-64 characters, may be replaced by the server
`performer` | string | Performer of the audio, 0-64 characters, may be replaced by the server
`caption` | string | Audio caption, 0-200 characters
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
