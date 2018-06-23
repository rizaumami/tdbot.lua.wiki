Changes the username of a supergroup or channel, requires creator privileges in the supergroup or channel.

```lua
setSupergroupUsername(supergroup_id, username, callback, data)
```

Field|Type|Description  
-----|----|----------- 
`supergroup_id` | int32 | Identifier of the supergroup or channel.
`username` | string | New value of the username. Use an empty string to remove the username.

## Example

* Changes the username of supergroup or channel `1234567890` to "justfortest".

  ```lua
  setSupergroupUsername(1234567890, 'justfortest')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Removes the username of supergroup or channel `1234567890`.

  ```lua
  setSupergroupUsername(1234567890, '')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```