Returns the terms of service.  
Can be called before authorization.

```lua
getTermsOfService()
```

## Example:

* Get the terms of service. 
  
  ```lua
  getTermsOfService()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "text",
    text = "By signing up for Telegram, you agree not to:\n\n- use our service to send spam or scam users.\n- promote violence on publicly viewable Telegram bots or channels.\n- post pornographic content on publicly viewable Telegram bots or channels.\n\nWe reserve the right to update these Terms of Service later."
  }  
  ```
