Changes the current TTL setting (sets a new self-destruct timer) in a secret chat and sends the corresponding message.

```lua
sendChatSetTtlMessage(chat_id, ttl, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.    
`ttl` | int32 | New TTL value, in seconds.
