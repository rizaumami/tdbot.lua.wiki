Returns full information about a group by its identifier  

```lua
getGroupFull(group_id)
```

Field|Type|Description  
-----|----|-----------  
`group_id` | int32 | Group identifier    

## Example

* Returns full information about group `1234567890`.
  
  ```lua
  getGroupFull(1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "groupFull",
    creator_user_id = 32536299,
    invite_link = "",
    members = {
      {
        -- members array --
      },
      [0] = {
        _ = "chatMember",
        bot_info = {
          _ = "botInfo",
          commands = {
            [0] = {
              _ = "botCommand",
              command = "help",
              description = "View the help message (in private)"
            }
          },
          description = "Saya adalah bot Telegram sederhana yang serbaguna. Selain memiliki banyak plugins untuk membantu menghidupkan percakapan dalam grup, jika dijadikan sebagai administrator supergroup, saya bisa membantu menjaganya."
        },
        inviter_user_id = 24904272,
        join_date = 1492575869,
        status = {
          _ = "chatMemberStatusMember"
        },
        user_id = 345829823
      }
    }
  }
  ```
