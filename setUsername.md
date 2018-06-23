Changes the username of the current user.  
If something changes, `updateUser` will be sent.

```lua
setUsername(username, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`username` | string | The new value of the username. Use an empty string to remove the username.

## Example

* Set username of the current user to "testusername".

  ```lua
  setUsername('testusername')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```

* Remove username of the current user.

  ```lua
  setUsername('')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```