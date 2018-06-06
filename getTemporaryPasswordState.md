Returns information about current temporary password. 

```lua
getTemporaryPasswordState()
```

## Example

* Returns information about current temporary password.

  ```lua
  getTemporaryPasswordState()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "temporaryPasswordState",
    has_password = true,
    valid_for = 52
  }
  ```
