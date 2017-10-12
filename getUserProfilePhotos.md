Returns profile photos of the user.  
Result of this query may be outdated: some photos may be already deleted.

```lua
getUserProfilePhotos(user_id, offset, limit)
```  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier  
`offset` | int32 | Photos to skip, must be non-negative  
`limit` | int32 | Maximum number of photos to be returned, can't be greater than 100    
