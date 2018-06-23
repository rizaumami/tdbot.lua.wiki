Marks all mentions in a chat as read.

```lua
readAllChatMentions(chat_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.

## Example

* Marks all mentions in chat `1234567890` as read.

  ```lua
  readAllChatMentions(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```