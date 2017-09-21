Generates new chat invite link, previously generated link is revoked.  
Available for group and channel chats.  
In groups can be called only by creator, in channels requires appropriate rights.  

```lua
exportChatInviteLink(chat_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  

## Example
  
  * Generates new chat invite link for chat `1234567890`.
  
  ```lua
  exportChatInviteLink(1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "chatInviteLink",
    invite_link = "https://t.me/joinchat/FD3EMovieSA42y0VViCDQ"
  }
  ```
  
