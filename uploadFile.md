Asynchronously uploads file to the cloud without sending it in a message.  
Updates updateFile will notify about upload progress and successful upload.  
The file will not have persistent identifier until it will be sent in a message.  

```lua
uploadFile(file_to_upload, file_type, priority)
```

Field|Type|Description  
-----|----|-----------  
`file` | InputFile | File to upload  
`file_type` | FileType | File type  
`priority` | int32 | Priority of upload, 1-32. The higher priority, the earlier file will be uploaded. If priorities of two files are equal then the first one for which uploadFile is called will be uploaded first  

## Example

```lua
```

Response:

```js
```
