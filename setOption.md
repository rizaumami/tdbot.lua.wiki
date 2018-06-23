Sets the value of an option. (Check the list of available options on https://core.telegram.org/tdlib/options.) Only writable options can be set.  
Can be called before authorization.

```lua
setOption(name, option_value, value, callback, data)
```  
  
Field|Type|Description  
-----|----|-----------  
`name` | string | Name of the option.   
`option_value` | string | Represents the value of an option.
`value` | OptionValue | New value of the option.

## Example

* Disable notifications about the user's contacts who have joined Telegram.

  ```lua
  setOption('disable_contact_registered_notifications', 'Boolean', 1)
  ```

  Response:

  ```js  
  {
    ["@type"] = "ok"
  }
  ```
