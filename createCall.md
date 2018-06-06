Creates new call.

```lua
createCall(user_id, udp_p2p, udp_reflector, min_layer, max_layer)
```  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | Identifier of user to call    
`udp_p2p` | Bool | True, if UDP peer to peer connections are supported
`udp_reflector` | Bool | True, if connection through UDP reflectors are supported
`min_layer` | int32 | Minimum supported layer, use 65
`max_layer` | int32 | Maximum supported layer, use 65

## Example

* Creates new call to `133780085`.

  ```lua
  createCall(133780085)
  ```
  
  Response:
  
  ```js
  {
    _ = "callId",
    id = 1
  }
  ```
