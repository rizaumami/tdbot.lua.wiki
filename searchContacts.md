Searches for the specified query in the first names, last names and usernames of the known user contacts.

```lua
searchContacts(query, limit, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`query` | string | Query to search for; can be empty to return all contacts.  
`limit` | int32 | Maximum number of users to be returned.

## Example

* Searches for query "Si Fulan" in the first names, last names and usernames of the known user contacts.

  ```lua
  searchContacts('Si Fulan', 1)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "users",
    total_count = 1,
    user_ids = {}
  }
  ```