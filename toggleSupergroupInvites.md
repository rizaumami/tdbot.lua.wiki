Toggles whether all members of a supergroup can add new members; requires appropriate administrator rights in the supergroup. 

```lua
toggleSupergroupInvites(supergroup_id, anyone_can_invite, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`supergroup_id` | int32 | Identifier of the supergroup.
`anyone_can_invite` | Bool | New value of `anyone_can_invite`

## Example

* Toggles whether all members of supergroup `1234567890` can add new members.

  ```lua
  toggleSupergroupInvites(1234567890, 1)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Toggles whether all members of supergroup `1234567890` can not add new members.

  ```lua
  toggleSupergroupInvites(1234567890, 0)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```