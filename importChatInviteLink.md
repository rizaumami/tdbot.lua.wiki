Imports chat invite link, adds current user to a chat if possible.  
Member will not be added until chat state will be synchronized with the server.  
Member will not be added if application is killed before it can send request to the server  

Field|Type|Description  
-----|----|-----------  
`invite_link` | string | Invite link to import. Should begin with "https://t.me/joinchat/", "https://telegram.me/joinchat/" or "https://telegram.dog/joinchat/"    

## Example

```js
{
  _ = "ok"
}
```
