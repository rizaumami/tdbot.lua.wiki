Removes pinned message in the supergroup channel.  
Needs appropriate rights in the channel.

```lua
unpinChannelMessage(channel_id)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel  

## Example
  
  * Removes pinned message in the supergroup channel `1234567890`.  
  
  ```lua
  unpinChannelMessage(1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
