Returns list of common chats with another given user.  
Chats are sorted by their type and creation date.

```lua
getCommonChats(user_id, offset_chat_id, limit)
```  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier     
`offset_chat_id` | int53 | Chat identifier to return chats from, use 0 for the first request  
`limit` | int32 | Maximum number of chats to be returned, up to 100    

## Example
  
  * Get list of common chats with user `133780085`. 
  
  ```lua
  getCommonChats(133780085, 0, 10)
  ```
  
  Response:
  
  ```js
  {
    _ = "chats",
    chat_ids = {
      -23435676,
      -98766543,
      -55557777,
      "-1001245364859",
      "-1001987664553",
      [0] = -98374645
    }
  }
  ```
  
