Reports some supergroup channel messages from a user as spam messages.

```lua
reportChannelSpam(channel_id, user_id, message_ids)
```  

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Channel identifier  
`user_id` | int32 | User identifier  
`message_ids` | vector<int53> | Identifiers of messages sent in the supergroup by the user, the list should be non-empty    

## Example

```js
{
  _ = "ok"
}
```
