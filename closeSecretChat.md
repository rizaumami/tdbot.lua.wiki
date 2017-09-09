Closes secret chat, effectively transfering its state to "Closed".  

```lua
closeSecretChat(secret_chat_id)
```

Field|Type|Description  
-----|----|-----------  
`secret_chat_id` | int32 | Secret chat identifier    

## Example

Closes secret chat `1234567890`.

```lua
closeSecretChat(1234567890)
```

Response:

```js
{
  _ = "ok"
}
```
