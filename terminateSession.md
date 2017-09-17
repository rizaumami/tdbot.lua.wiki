Terminates another session of logged in user. 

```lua
terminateSession(session_id)
```

Field|Type|Description  
-----|----|-----------  
`session_id` | int64 | Session identifier  

## Example
  
  * Terminates session `9138122827689891472` of logged in user. 
  
  ```lua
  terminateSession(9138122827689891472)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
