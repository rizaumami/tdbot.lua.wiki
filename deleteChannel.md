Deletes channel along with all messages in corresponding chat.  
Releases channel username and removes all members.  
Needs creator privileges in the channel.  
Channels with more than 1000 members can't be deleted.

```lua
deleteChannel(channel_id)
```  

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel    

## Example
  
  * Deletes channel `1234567890` along with all messages in corresponding chat.  
  
  ```lua
  deleteChannel(1234567890)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
