Discards a call.

```lua
discardCall(call_id, is_disconnected, duration, connection_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`call_id` | int32 | Call identifier.  
`is_disconnected` | Bool | True, if users was disconnected. 
`duration` | int32 | The call duration, in seconds.
`connection_id` | int64 | Identifier of the connection used during the call.

## Example

* Discards a call id `3`.

  ```lua
  discardCall(3)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ``