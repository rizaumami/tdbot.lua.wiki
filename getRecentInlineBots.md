Returns up to 20 recently used inline bots in the order of their last usage.

```lua
getRecentInlineBots(callback, data)
```
## Example

* Get up to 20 recently used inline bots in the order of their last usage.

  ```lua
  getRecentInlineBots()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "users",
    total_count = 0,
    user_ids = {}
  }
  ```
