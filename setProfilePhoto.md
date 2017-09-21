Uploads new profile photo for logged in user.    
Photo will not change until change will be synchronized with the server.    
Photo will not be changed if application is killed before it can send request to the server.    
If something changes, `updateUser` will be sent.  

```lua
setProfilePhoto(photo)
```

Field|Type|Description  
-----|----|-----------  
`photo` | InputFile | Profile photo to set. `inputFileId` and `inputFilePersistentId` may be unsupported  

## Example
  
  * Uploads new profile photo from `/tmp/photo.jpg` for logged in user.   
  
  ```lua
  setProfilePhoto('/tmp/photo.jpg')
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
