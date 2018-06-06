Checks the authentication token of a bot; to log in as a bot.  
Works only when the current authorization state is `authorizationStateWaitPhoneNumber`.  
Can be used instead of `setAuthenticationPhoneNumber` and `checkAuthenticationCode` to log in.

```lua
checkAuthenticationBotToken()
```

Field|Type|Description  
-----|----|-----------  
`token` | string | The bot token

## Example

* Checks the authentication token of a bot; to log in as a bot.  

  ```lua
  checkAuthenticationBotToken('123456789:ABCD-dEF2ghijK6Lmno5pQRSt_u5VwXYZPSc')
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
