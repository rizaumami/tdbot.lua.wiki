Returns information about a secret chat by its identifier.  
This is an offline request.

```lua
getSecretChat(secret_chat_id)
```

Field|Type|Description  
-----|----|-----------  
`secret_chat_id` | int32 | Secret chat identifier    

## Example

* Returns information about secret chat `697402367`.
  
  ```lua
  getSecretChat(697402367)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "secretChat",
    id = 697402367,
    is_outbound = true,
    key_hash = "MaemNasi+t8v9kQLvka0sFMO615eQCJZ68y4UFy8Rmayo5wF",
    layer = 73,
    state = {
      ["@type"] = "secretChatStateReady"
    },
    ttl = 0,
    user_id = 123456789
  }  
  ```
