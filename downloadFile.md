Asynchronously downloads file from cloud.  
Updates updateFile will notify about download progress and successful download.

```lua
downloadFile(file_id, priority)
```  

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of file to download  
`priority` | int32 | Priority of download, 1-32. The higher priority, the earlier file will be downloaded. If priorities of two files are equal then the last one for which downloadFile is called will be downloaded first    

## Example
  
  * Asynchronously downloads file `234` from cloud uses the highest priority.  
  
  ```lua
  downloadFile(234, 32)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
