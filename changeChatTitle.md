Changes chat title.  
Works only for group and channel chats.  
Requires administrator rights in groups and appropriate administrator right in channels.  
Title will not change before request to the server completes  

```lua
changeChatTitle(chat_id, title)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`title` | string | New title of the chat, 1-255 characters  

## Example

Changes chat `1234567890` title's to "Chat PlayGround".  

```lua
changeChatTitle(1234567890, 'Chat PlayGround')
```

Response:

```js
{
  _ = "ok"
}
```
