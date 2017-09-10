Changes chat draft message.  

```lua
changeChatDraftMessage(chat_id, reply_to_message_id, text, disable_web_page_preview, clear_draft, entities, parse_mode)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`reply_to_message_id` | Identifier of a message to reply to or 0
`text` | string | Text to send
`disable_web_page_preview` | Bool | Pass true to disable rich preview for link in the message text
`clear_draft` | Bool | Pass true if chat draft message should be deleted
`entities` | vector<textEntity> | Bold, Italic, Code, Pre, PreCode and TextUrl entities contained in the text. Non-bot users can't use TextUrl entities. Can't be used with non-null parse_mode 
`parse_mode` | string | Text parse mode, nullable. Can't be used along with enitities. `html`, `md` or `markdown`.

## Example

Changes chat draft message in chat `1234567890` to "Test change draft message".  

```lua
changeChatDraftMessage(1234567890, 0, 'Test change draft message', 1, 0, nil, 'html')
```

Response:

```js
{
  _ = "ok"
}
```
