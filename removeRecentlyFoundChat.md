Removes a chat from the list of recently found chats.

```lua
removeRecentlyFoundChat(chat_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat to be removed.

## Example

* Removes chat `1234567890` from the list of recently found chats.

  ```lua
  removeRecentlyFoundChat(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
