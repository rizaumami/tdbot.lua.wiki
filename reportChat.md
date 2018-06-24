Reports a chat to the Telegram moderators.  
Supported only for supergroups, channels, or private chats with bots, since other chats can't be checked by moderators.

```lua
reportChat(chat_id, reason, text, message_ids, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.
`reason` | string | The reason for reporting the chat; `Spam`, `Violence`, `Pornography` and `Custom`.
`text` | string | Report text.
`message_ids` | vector<int53> | Identifiers of reported messages, if any.

## Example

* Report message id `212` in chat `1234567890` for spam.

  ```lua
  reportChat(1234567890, 'Spam', 'Spamming', '{[0]=212}')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```