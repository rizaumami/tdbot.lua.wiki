Returns information about channel members or banned users.  
Can be used only if channel_full->can_get_members == true.  
Administrator privileges may be additionally needed for some filters.

```lua
getChannelMembers(channel_id, offset, limit, member_filter, search_query)
```  

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel  
`filter` | ChannelMembersFilter | Kind of channel users to return, defaults to channelMembersRecent     
`offset` | int32 | Number of channel users to skip     
`limit` | int32 | Maximum number of users be returned, can't be greater than 200    
