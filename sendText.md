Text message.

```lua
sendText(chat_id, reply_to_message_id, text, disable_notification, from_background, reply_markup, disable_web_page_preview, parse_mode, clear_draft, entities)
```

Field|Type|Description  
-----|----|--------- 
`text` | string | Text to send
`disable_web_page_preview` | Bool | Pass true to disable rich preview for link in the message text
`clear_draft` | Bool | Pass true if chat draft message should be deleted
`entities` | vector<textEntity> | Bold, Italic, Code, Pre, PreCode and TextUrl entities contained in the text. Non-bot users can't use TextUrl entities. Can't be used with non-null parse_mode
`parse_mode` | TextParseMode |Text parse mode, nullable. Can't be used along with enitities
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
