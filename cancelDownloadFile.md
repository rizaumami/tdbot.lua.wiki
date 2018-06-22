Stops the downloading of a file.  
If a file has already been downloaded, does nothing. 

```lua
cancelDownloadFile(file_id, only_if_pending, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of a file to stop downloading.
`only_if_pending` | Bool | Pass true to stop downloading only if it hasn't been started, i.e. request hasn't been sent to server.

## Example

* Stops downloading file (id) `234`. 

  ```lua
  cancelDownloadFile(234)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
