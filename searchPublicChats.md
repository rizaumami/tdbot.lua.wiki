Searches public chats by prefix of their username.  
Currently only private and channel (including supergroup) chats can be public.  
Returns meaningful number of results.  
Returns nothing if length of the searched username prefix is less than 5.  
Excludes private chats with contacts from the results.

```lua
searchPublicChat(username_prefix)
```

Field|Type|Description  
-----|----|-----------  
`username_prefix` | string | Prefix of the username to search    

## Example
  
  * Searches public chats prefix by username "pegel". 
  
  ```lua
  searchPublicChat('pegel')
  ```
  
  Response:
  
  ```js
  {
    _ = "chats",
    chat_ids = {
      112350641,
      383115544,
      [0] = 98067533
    }
  }
  ```
