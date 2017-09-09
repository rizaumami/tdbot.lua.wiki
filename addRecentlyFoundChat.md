Adds chat to the list of recently found chats.  
The chat is added to the beginning of the list.  
If the chat is already in the list, at first it is removed from the list  

```lua
addRecentlyFoundChat(chat_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat to add    

## Example

* Add chat `1234567890` to the list of recently found chats.

```lua
addRecentlyFoundChat(123456789)
```

Response:

```js
{
  _ = "ok"
}
```
