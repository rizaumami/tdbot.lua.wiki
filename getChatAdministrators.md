Returns a list of users who are administrators of the chat.

```lua
getChatAdministrators(chat_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier

## Example

* Get a list of users who are administrators of the chat `1234567890`.

  ```lua
  getChatAdministrators(1234567890)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "users",
    total_count = 3,
    user_ids = {
      777777777,
      888888888,
      [0] = 999999999
    }
  }
  ```
