Returns information on whether the current chat can be reported as spam.

```lua
getChatReportSpamState(chat_id, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  

## Example

* Get information on whether chat `1234567890` can be reported as spam.

  ```lua
  getChatReportSpamState(1234567890)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "chatReportSpamState",
    can_report_spam = false
  }  
  ```