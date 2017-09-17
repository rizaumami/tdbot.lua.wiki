Enables or disables sender signature on sent messages in the channel.  
Needs appropriate rights in the channel.  
Not available for supergroups.  

```lua
toggleChannelSignMessages(channel_id, sign_messages)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel   
`sign_messages` | Bool | New value of `sign_messages`  


## Example
  
  * Enables sender signature on sent messages in channel `1234567890`.  
  
  ```lua
  toggleChannelSignMessages(1234567890, 1)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
  * Disables sender signature on sent messages in channel `1234567890`.  
  
  ```lua
  toggleChannelSignMessages(1234567890, 0)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
