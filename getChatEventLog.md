Returns list of service actions taken by chat members and administrators in the last 48 hours, available only in channels.  
Requires administrator rights.  
Returns result in reverse chronological order, i.e. in order of decreasing `event_id`.

```lua
etChatEventLog(chat_id, search_query, from_event_id, limit, user_ids, message_edits, message_deletions, message_pins, member_joins, member_leaves, member_invites, member_promotions, member_restrictions, info_changes, setting_changes)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier   
`query` | string | Search query to filter events 
`from_event_id` | int64 | Identifier of an event from which to return result, you can use 0 to get results from the latest events     
`limit` | int32 | Maximum number of events to return, can't be greater than 100     
`filters` | chatEventLogFilters | Types of events to return, defaults to all  
`user_ids` | vector<int32> | User identifiers, which events to return, defaults to all users    
