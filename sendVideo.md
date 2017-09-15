Video message.

```lua
sendVideo(chat_id, reply_to_message_id, video, thumb, added_sticker_file_ids, duration, width, height, caption, ttl, disable_notification, from_background, reply_markup)
```

Field|Type|Description  
-----|----|-----------  
`video` | inputFile | Video to send
`thumb` | inputThumb | Video thumb, if available
`added_sticker_file_ids` | vector<int32> | File identifiers of stickers added onto the video
`duration` | int32 | Duration of the video in seconds
`width` | int32 | Video width @height Video height
`caption` | string | Video caption, 0-200 characters
`ttl` | int32 | Video TTL in seconds, 0-60. Non-zero TTL can be only specified in private chats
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
