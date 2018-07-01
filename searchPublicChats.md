Searches public chats by looking for specified query in their username and title.  
Currently only private chats, supergroups and channels can be public.  
Returns a meaningful number of results.  
Returns nothing if the length of the searched username prefix is less than 5.  
Excludes private chats with contacts and chats from the chat list from the results.

```lua
searchPublicChats(query, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`query` | string | Query to search for

## Example
  
* Searches public chats by looking for "pegel" in their username and title.  
  
  ```lua
  searchPublicChats('pegel')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "chats",
    chat_ids = {
      "-1001022280240",
      98067533
    }
  }
  ```
