Toggles the "All members are admins" setting in basic groups; requires creator privileges in the group.

```lua
toggleBasicGroupAdministrators(basic_group_id, everyone_is_administrator, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`basic_group_id` | int32 | Identifier of the basic group.
`everyone_is_administrator` | Bool | New value of `everyone_is_administrator`. 


## Example

* Toggles on the "All members are admins" setting in basic groups `1234567890`.

  ```lua
  toggleBasicGroupAdministrators(1234567890, 1)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Toggles off the "All members are admins" setting in basic groups `1234567890`.

  ```lua
  toggleBasicGroupAdministrators(1234567890, 0)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```