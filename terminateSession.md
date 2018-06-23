Terminates a session of the current user.

```lua
terminateSession(session_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`session_id` | int64 | Session identifier.  

## Example
  
* Terminates session `9138122827689891472` of the current user. 
  
  ```lua
  terminateSession(9138122827689891472)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
