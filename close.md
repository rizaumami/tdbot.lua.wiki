Closes the TDLib instance.  
All databases will be flushed to disk and properly closed.  
After the close completes, `updateAuthorizationState` with `authorizationStateClosed` will be sent.

```lua
close()
```

## Example

* Closes the TDLib instance.

  ```lua
  close()
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
