Toggles whether the message history of a supergroup is available to new members; requires appropriate administrator rights in the supergroup.

```lua
toggleSupergroupIsAllHistoryAvailable(supergroup_id, is_all_history_available, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`supergroup_id` | int32 | The identifier of the supergroup.
`is_all_history_available` | Bool | The new value of `is_all_history_available`.

## Example

* Toggles whether the message history of supergroup `1234567890` is available to new members.

  ```lua
  toggleSupergroupIsAllHistoryAvailable(1234567890, 1)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Toggles whether the message history of supergroup `1234567890` is not available to new members.

  ```lua
  toggleSupergroupIsAllHistoryAvailable(1234567890, 0)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```