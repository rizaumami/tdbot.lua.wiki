Returns all website where the current user used Telegram to log in.

```lua
getConnectedWebsites(callback, data)
```
## Example

* Get all website where the current user used Telegram to log in.

  ```lua
  getConnectedWebsites()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "connectedWebsites",
    websites = {}
  }  
  ```
