Closes a secret chat, effectively transfering its state to `secretChatStateClosed`.

```lua
closeSecretChat(secret_chat_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`secret_chat_id` | int32 | Secret chat identifier.    

## Example

* Closes secret chat id `1234567890`.

  ```lua
  closeSecretChat(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
