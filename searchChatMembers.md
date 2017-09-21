Searches for the specified query in the first name, last name and username among members of the specified chat.  
Requires administrator rights in broadcast channels.

```lua
searchChatMembers(chat_id, query, limit)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`query` | string | Query to search for    
`limit` | int32 | Maximum number of users to be returned    

## Example
  
  * Searches "@tgramindobot" among members of chat `1234567890`. Limit search result to 1. 
  
  ```lua
  searchChatMembers(1234567890, 'tgramindobot', 1)
  ```  
  
  Response:
  
  ```js
  {
    _ = "chatMembers",
    members = {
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
        inviter_user_id = 0,
        join_date = 1505154707,
        status = {
          _ = "chatMemberStatusMember"
        },
        user_id = 345829823
      }
    },
    total_count = 1
  }
  ```
