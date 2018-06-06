Succeeds after a specified amount of time has passed.  
Can be called before authorization.

```lua
setAlarm(seconds)
```

Field|Type|Description  
-----|----|-----------  
`seconds` | double | Number of seconds before the function returns  

## Example
  
  * Returns Ok after `300` seconds.
  
  ```lua
  setAlarm(360)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
