Returns the value of an option by its name. (Check the list of available options on https://core.telegram.org/tdlib/options.)  
Can be called before authorization.

```lua
getOption(name)
```

Field|Type|Description  
-----|----|-----------  
`name` | string | The name of the option.

## Example

* Returns value of `my_id`

  ```lua
  getOption('my_id')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "optionValueInteger",
    value = 11223344
  }
  ```

* Returns value of `authorization_date`

  ```lua
  getOption('authorization_date')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "optionValueInteger",
    value = 1518316196
  }
  ```
  
