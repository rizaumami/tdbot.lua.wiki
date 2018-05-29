Uses current user IP to found his country.  
Returns two-letter ISO 3166-1 alpha-2 country code.  
Can be called before authorization

```lua
getCountryCode()
```
## Example

*  Returns current user's country code.

  ```javascript
  {
    ["@type"] = "text",
    text = "ID"
  }
  ```