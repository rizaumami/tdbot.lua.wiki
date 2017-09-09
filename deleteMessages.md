Deletes messages  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_ids` | vector<int53> | Identifiers of messages to delete  
`revoke` | Bool | Pass true to try to delete sent messages for all chat members (may fail if messages are too old). Is always true for Channels and SecretChats    

## Example

```js
{
  _ = "ok"
}
```
