Stops file downloading.  
If file is already downloaded, does nothing.  

```lua
cancelDownloadFile(file_id)
```

Field|Type|Description  
-----|----|-----------  
`file_id` | int32 | Identifier of file to cancel download    

## Example

Stops downloading file (id) `234`. 

```lua
cancelDownloadFile(234)
```

Response:

```js
{
  _ = "ok"
}
```
