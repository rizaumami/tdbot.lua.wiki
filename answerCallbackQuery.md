Bots only.  
Sets result of a callback query  

```lua
answerCallbackQuery(callback_query_id, text, show_alert, url, cache_time)
```

Field|Type|Description  
-----|----|-----------  
`callback_query_id` | int64 | Identifier of the callback query  
`text` | string | Text of the answer     
`show_alert` | Bool | If true, an alert should be shown to the user instead of a toast     
`url` | string | Url to be opened     
`cache_time` | int32 | Allowed time to cache result of the query in seconds  
