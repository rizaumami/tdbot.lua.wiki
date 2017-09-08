Returns set up recovery email.  
This method can be used to verify a password provided by the user  

```lua
getRecoveryEmail(password)
```

Field|Type|Description  
-----|----|-----------  
`password` | string | Current user password    

**Response**

```js
{
  _ = "recoveryEmail",
  recovery_email = "pulan@emailprovider.org"
}
```