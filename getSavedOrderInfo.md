Returns saved order info, if any.

```lua
getSavedOrderInfo(callback, data)
```

## Example

* Get saved order info if any.
  
  ```lua
  getSavedOrderInfo()
  ```
    
  Response:
  
  ```js
  {
    ["@type"] = "error",
    code = 404,
    message = "Not Found"
  }
  ```
