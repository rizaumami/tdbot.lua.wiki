  
Returns profile photos of the user.  
Result of this query may be outdated: some photos may be already deleted  
@user_id User identifier  
@offset Photos to skip, must be non-negative  
@limit Maximum number of photos to be returned, can't be greater than 100  
Field|Type|Description  
-----|----|-----------  
`user_id` | int32 |   
`offset` | int32 |   
`limit` | int32|  
