Searches for specified query in the title and username of known chats, offline request.  
Returns chats in the order of them in the chat list.

```lua
searchChats(query, limit)
```  

Field|Type|Description  
-----|----|-----------  
`query` | string | Query to search for, if query is empty, returns up to 20 recently found chats  
`limit` | int32 | Maximum number of chats to be returned    

## Example
  
  * Searches "test" in the title of known chats. Limit search result to 5.
  
  ```lua
  searchChats('test', 5)
  ```
  
  Response:
  
  ```js
  {
    _ = "chats",
    chat_ids = {
      [0] = "-1001122667743"
    }
  }
  ```
