Changes status of the chat member, need appropriate privileges.  
This function is currently not suitable for adding new members to the chat, use addChatMember instead.  
Status will not be changed until chat state will be synchronized with the server.  
Status will not be changed if application is killed before it can send request to the server  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`user_id` | int32 | Identifier of the user to edit status  
`status` | ChatMemberStatus | New status of the member in the chat    

## Example

```js
{
  _ = "ok"
}
```
