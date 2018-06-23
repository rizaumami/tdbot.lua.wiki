Uploads a new profile photo for the current user.  
If something changes, `updateUser` will be sent.

```lua
setProfilePhoto(photo, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`photo` | InputFile | Profile photo to set. `inputFileId` and `inputFileRemote` may still be unsupported.

## Example
  
* Uploads new profile photo from `/tmp/photo.jpg` for the current user.   
  
  ```lua
  setProfilePhoto('/tmp/photo.jpg')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
