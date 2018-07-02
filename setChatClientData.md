Changes client data associated with a chat.

```lua
setChatClientData(chat_id, client_data, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.  
`client_data` | string | New value of client_data.  

## Example

* Changes client data associated with chat `1234567890`.

  ```lua
  setChatClientData(1234567890, 'Test setChatClientData')
  ```

  Example:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
