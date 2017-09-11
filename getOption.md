Returns value of an option by its name.  
See list of available options on https://core.telegram.org/tdlib/options.  
Can be called before authorization  

```lua
getOption(name)
```

Field|Type|Description  
-----|----|-----------  
`name` | string | Name of the option    

## Example

* Returns value of `my_id`

  ```lua
  getOption('my_id')
  ```
  
  Response:
  
  ```js
  {
    _ = "optionValueInteger",
    value = 339592328
  }
  ```

* Returns value of `authorization_date`

  ```lua
  getOption('authorization_date')
  ```
  
  Response:
  
  ```js
  {
    _ = "optionValueInteger",
    value = 1504948644
  }
  
