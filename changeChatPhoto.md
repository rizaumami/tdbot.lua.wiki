Changes chat photo.  
Works only for group and channel chats.  
Requires administrator rights in groups and appropriate administrator right in channels.  
Photo will not change before request to the server completes  

```lua
changeChatPhoto(chat_id, photo)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier     
`photo` | InputFile | New chat photo. You can use zero InputFileId to delete chat photo. Files accessible only by HTTP URL are not acceptable    

## Example

Changes chat `1234567890` photo using photo from `/tmp/foto.jpg`. 

```lua
changeChatPhoto(1234567890, '/tmp/foto.jpg')
```

Response:

```js
{
  _ = "ok"
}
```
