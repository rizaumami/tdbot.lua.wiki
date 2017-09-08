Returns information about a file, offline request  

```lua
getFile(file_id)
```

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of the file to get    

**Response**

```js
{
  _ = "file",
  id = 262,
  is_being_downloaded = false,
  is_being_uploaded = false,
  local_size = 0,
  path = "",
  persistent_id = "CANDAgADNgYAAmMr4gkLaVXsGqfywQI",
  remote_size = 46568,
  size = 46568
}
```