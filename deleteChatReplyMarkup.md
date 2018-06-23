Deletes the default reply markup from a chat.  
Must be called after a one-time keyboard or a `ForceReply` reply markup has been used.  
`UpdateChatReplyMarkup` will be sent if the reply markup will be changed.

```lua
deleteChatReplyMarkup(chat_id, message_id, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_id` | int53 | The message identifier of the used keyboard.


## Example

* Deletes the default reply markup message id `234` from chat `1234567890`.  

  ```lua
  deleteChatReplyMarkup(1234567890, 234)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```