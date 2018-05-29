Returns the current authorization state; this is an offline request.  
For informational purposes only.  
Use updateAuthorizationState instead to maintain the current authorization state

```lua
getAuthorizationState()
```

## Example

* Get current authorization state.
  
  ```lua
  getAuthorizationState()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "authorizationStateReady"
  }
  ```
