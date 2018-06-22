Changes the bio of the current user.

```lua
setBio(bio)
```

Field|Type|Description  
-----|----|-----------  
`bio` | string | The new value of the user bio; 0-70 characters without line feeds.

## Example

* Set current user's bio to "WhatsApp Doc?".

  ```lua
  setBio('WhatsApp Doc?')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```