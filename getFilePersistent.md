Returns information about a file by its persistent id, offline request.  
May be used to register a URL as a file for further uploading or sending as message.  

```lua
getFilePersistent(persistent_file_id, file_type)
```

Field|Type|Description  
-----|----|-----------  
`persistent_file_id` | string | Persistent identifier of the file to get     
`file_type` | FileType | File type, if known    

## Example

* Get information about file `BBQDBQADCgADPH8RVSkAAQodoeYRFgI`. 
  
  ```lua
  getFilePersistent(BBQDBQADCgADPH8RVSkAAQodoeYRFgI)
  ```
  
  Response:
  
  ```js
  {
    _ = "file",
    id = 5,
    is_being_downloaded = false,
    is_being_uploaded = false,
    local_size = 0,
    path = "",
    persistent_id = "BBQDBQADCgADPH8RVSkAAQodoeYRFgI",
    remote_size = 34681,
    size = 34681
  }
  ```
