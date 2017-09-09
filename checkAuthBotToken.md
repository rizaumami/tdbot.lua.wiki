Check bot's authentication token to log in as a bot.  
Works only when getAuthState returns authStateWaitPhoneNumber.  
Can be used instead of setAuthPhoneNumber and checkAuthCode to log in.  
Returns authStateOk on success  

```lua
checkAuthBotToken(token)
```

Field|Type|Description  
-----|----|-----------  
`token` | string | Bot token    

## Example 

Check bot's authentication token `424607057:AAEWYP5DvPyIwE5_vytQzAlDY96bfYIdyNo` to log in as a bot. 

```lua
checkAuthBotToken('424607057:AAEWYP5DvPyIwE5_vytQzAlDY96bfYIdyNo')
```

Response:

```js
{
  _ = "authStateOk"
}
```
