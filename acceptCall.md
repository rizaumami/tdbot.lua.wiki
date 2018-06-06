Accepts incoming call.

```lua
acceptCall(call_id, udp_p2p, udp_reflector)
```

Field|Type|Description  
-----|----|-----------  
`call_id` | int32 | Call identifier    
`udp_p2p` | Bool | True, if UDP peer to peer connections are supported
`udp_reflector` | Bool | True, if connection through UDP reflectors are supported

## Example

* Accepts incoming call.
  
  ```lua
  acceptCall(1234567890, 1, 1)
  ```
  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```