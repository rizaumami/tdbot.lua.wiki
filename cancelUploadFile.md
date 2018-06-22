Stops the uploading of a file.  
Supported only for files uploaded by using `uploadFile`.  
For other files the behavior is undefined.

```lua
cancelUploadFile(file_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of the file to stop uploading.

## Example

* Cancel uploading file `234`.

  ```lua
  cancelUploadFile(234)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
