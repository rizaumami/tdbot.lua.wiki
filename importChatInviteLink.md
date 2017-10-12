Imports chat invite link, adds current user to a chat if possible.  
Member will not be added until chat state will be synchronized with the server.  
Member will not be added if application is killed before it can send request to the server.

```lua
importChatInviteLink(invite_link)
```  

Field|Type|Description  
-----|----|-----------  
`invite_link` | string | Invite link to import. Should begin with "https://t.me/joinchat/", "https://telegram.me/joinchat/" or "https://telegram.dog/joinchat/"    

## Example

* Join a chat by its invite link.

  ```lua
  importChatInviteLink('https://t.me/joinchat/AbC12dEfgh3IJKlmNOPqRs')
  ```
  
  Response:

  ```js
  {
    _ = "ok"
  }
  ```
  
