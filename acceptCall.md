Accepts incoming call.

```lua
acceptCall(call_id, udp_p2p, udp_reflector, min_layer, max_layer)
```

Field|Type|Description  
-----|----|-----------  
`call_id` | int32 | Call identifier    
`udp_p2p` | Bool | True, if UDP peer to peer connections are supported
`udp_reflector` | Bool | True, if connection through UDP reflectors are supported
`min_layer` | int32 | Minimum supported layer, use 65
`max_layer` | int32 | Maximum supported layer, use 65
