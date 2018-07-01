Creates a new call.

```lua
createCall(user_id, udp_p2p, udp_reflector, min_layer, max_layer, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | Identifier of the user to be called.
`udp_p2p` | Bool | True, if UDP peer-to-peer connections are supported.
`udp_reflector` | Bool | True, if connection through UDP reflectors is supported.
`min_layer` | int32 | Minimum supported API layer; use 65.
`max_layer` | int32 | Maximum supported API layer; use 65.

## Example

* Call user `133780085`.

  ```lua
  createCall(133780085, 1, 1)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "callId",
    id = 1
  }
  ```
