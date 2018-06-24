Returns the current privacy settings.

```lua
getUserPrivacySettingRules(setting, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`setting` | string | The privacy setting: `ShowStatus`, `AllowChatInvites` or `AllowCalls`.

## Example

* Get the current privacy settings for whether the user can be called.

  ```lua
  getUserPrivacySettingRules('AllowCalls')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "userPrivacySettingRules",
    rules = {
      {
        ["@type"] = "userPrivacySettingRuleAllowAll"
      }
    }
  }
  ```


