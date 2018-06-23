Removes the pinned message from a supergroup or channel; requires appropriate administrator rights in the supergroup or channel.

```lua
unpinSupergroupMessage(supergroup_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`supergroup_id` | int32 | Identifier of the supergroup or channel.

## Example

* Removes the pinned message from chat `1234567890`.

  ```lua
  unpinSupergroupMessage(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```