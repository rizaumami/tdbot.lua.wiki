Gives or revokes right to invite new members to all current members of the channel.  
Needs appropriate rights in the channel.  
Available only for supergroups.  
  
```lua
toggleChannelInvites(channel_id, anyone_can_invite)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel   
`anyone_can_invite` | Bool | New value of `anyone_can_invite`  

## Example
  
  * Gives right to invite new members to all current members of channel `1234567890`. 
  
  ```lua
  toggleChannelInvites(1234567890, 1)
  ```
  
  response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
  * Revokes right to invite new members to all current members of channel `1234567890`. 
  
  ```lua
  toggleChannelInvites(1234567890, 0)
  ```
  
  response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
