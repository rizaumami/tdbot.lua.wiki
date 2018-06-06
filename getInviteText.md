Returns the default text for invitation messages to be used as a placeholder when the current user invites friends to Telegram. 

```lua
getInviteText()
```

## Example

* Returns invite text for invitation of new users.

  ```lua
  getInviteText()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "text",
    text = "https://telegram.org/dl"
  }  
  ```
  
