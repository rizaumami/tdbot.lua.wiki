Returns Ok after specified amount of the time passed.  
Can be called before authorization.  

```lua
setAlarm(seconds)
```

Field|Type|Description  
-----|----|-----------  
`seconds` | double | Number of seconds before that function returns  

## Example
  
  * Returns Ok after `300` seconds.
  
  ```lua
  setAlarm(360)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
