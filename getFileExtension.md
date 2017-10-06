Returns file's extension guessing only by its mime type.  
Returns empty string on failure.  
Offline method.  
Can be called before authorization.  
Can be called synchronously.  
 
```lua
getFileExtension(mimet_ype)
```

Field|Type|Description  
-----|----|--------- 
`mime_type` | string | Mime type of the file

## Example

* Returns file's extension guessing only by its mime type. 
  
  ```lua
  getFileExtension('application/javascript')
  ```
  
  Response:
  
  ```js
  {
    _ = "text",
    text = "js"
  }
  ```
