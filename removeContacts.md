Removes users from the contacts list.

```lua
removeContacts(user_ids, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`user_ids` | vector<int32> | Identifiers of users to be deleted.

## Example

* Removes user `133780085` from the contacts list. 

  ```lua
  deleteContacts('{[0] = 133780085}')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Removes users `133780085`, `11111111`, and `98765432` from the contacts list. 

  ```lua
  deleteContacts('{[0] = 133780085, 11111111, 98765432}')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
