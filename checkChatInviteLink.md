Checks chat invite link for validness and returns information about the corresponding chat  

```lua
checkChatInviteLink(invite_link)
```

Field|Type|Description  
-----|----|-----------  
`invite_link` | string | Invite link to check. Should begin with "https://t.me/joinchat/", "https://telegram.me/joinchat/" or "https://telegram.dog/joinchat/"    

## Example

Checks chat invite link `https://t.me/joinchat/AfB258FbYzKxXccCn79V_g` for its validness.

```lua
checkChatInviteLink('https://t.me/joinchat/AfB258FbYzKxXccCn79V_g')
```

Response:

```js
{
  _ = "chatInviteLinkInfo",
  chat_id = "-1001006508200",
  is_channel = true,
  is_group = false,
  is_public_channel = false,
  is_supergroup_channel = true,
  member_count = 0,
  member_user_ids = {},
  photo = {
    _ = "chatPhoto",
    big = {
      _ = "file",
      id = 28,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQATECPKMgAEZqw4YmGVg5tr1gEAAQI",
      remote_size = 0,
      size = 0
    },
    small = {
      _ = "file",
      id = 27,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQATECPKMgAEh9twLpxUJgJp1gEAAQI",
      remote_size = 0,
      size = 0
    }
  },
  title = "Supergroup PlayGround"
}
```
