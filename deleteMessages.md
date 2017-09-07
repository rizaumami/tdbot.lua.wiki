Deletes messages  
@chat_id Chat identifier  
@message_ids Identifiers of messages to delete  
@revoke Pass true to try to delete sent messages for all chat members (may fail if messages are too old).  
Is always true for Channels and SecretChats  
Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 |   
`message_ids` | vector<int53> |   
`revoke` | Bool|  
