Searches for the specified query in the title and username of already known chats, this is an offline request.  
Returns chats in the order seen in the chat list.

```lua
searchChats(query, limit, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`query` | string | Query to search for. If the query is empty, returns up to 20 recently found chats
`limit` | int32 | Maximum number of chats to be returned

## Example
  
* Searches "Pegel" in the title of known chats. Limit search result to 5.
  
  ```lua
  searchChats('Pegel', 5)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "chats",
    chat_ids = {
      "-1001031861112",
      -15387310
    }
  }
  ```
