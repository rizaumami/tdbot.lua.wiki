Deletes profile photo.  
If something changes, updateUser will be sent.

```lua
deleteProfilePhoto(profile_photo_id)
```  

Field|Type|Description  
-----|----|-----------  
`profile_photo_id` | int64 | Identifier of profile photo to delete    

## Example
  
  * Deletes profile photo which its id is `42`.  
  
  ```lua
  deleteProfilePhoto(42)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
