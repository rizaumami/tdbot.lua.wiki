Deletes a file from TDLib file cache.

```lua
deleteFile(file_id, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of the file to delete    

## Example
  
* Deletes file `17` from TDLib file cache.
  
  ```lua
  deleteFile(17)
  ```  
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
