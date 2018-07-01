Returns the MIME type of a file, guessed by its extension.  
Returns an empty string on failure.  
This is an offline method.  
Can be called before authorization.  
Can be called synchronously.

```lua
getFileMimeType(file_name, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`file_name` | string | The name of the file or path to the file.

## Example

* Get the MIME type of a file, guessed by its extension.  

  ```lua
  getFileMimeType('/tmp/photo.jpg')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "text",
    text = "image/jpeg"
  }
  ```