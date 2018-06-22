Generates a new invite link for a chat; the previously generated link is revoked.  
Available for basic groups, supergroups, and channels.  
In basic groups this can be called only by the group's creator; in supergroups and channels this requires appropriate administrator rights.

```lua
generateChatInviteLink(chat_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.

## Example

* Generates a new invite link for chat `1234567890`.

  ```lua
  generateChatInviteLink(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "chatInviteLink",
    invite_link = "https://t.me/joinchat/ThisisFakEiNV_Itel1nK"
  }
  ```