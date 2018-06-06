Adds many new members to the chat.  
Currently, available only for channels.  
Can't be used to join the channel.  
Member will not be added until chat state will be synchronized with the server.  
Member will not be added if application is killed before it can send request to the server  

```lua
addChatMembers(chat_id, user_ids)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier   
`user_ids` | vector<int32> | Identifiers of the users to add  

## Example

Invite `111111111`, `222222222`, and `333333333` into chat `1234567890`

```lua
addChatMembers(1234567890, {[0] = 111111111, 222222222, 333333333})
```

Response:

```js
{
  ["@type"] = "ok"
}
```
