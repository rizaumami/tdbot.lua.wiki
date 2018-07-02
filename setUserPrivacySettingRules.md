Changes user privacy settings.

```lua
setUserPrivacySettingRules(setting, rules, allowed_user_ids, restricted_user_ids, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`setting` | string | The privacy setting: `ShowStatus`, `AllowChatInvites` or `AllowCalls`.
`rules` | string | The new privacy rules: `AllowAll`, `AllowContacts`, `AllowUsers`, `RestrictAll`, `RestrictContacts` or `RestrictUsers`.
`allowed_user_ids` | vector&lt;int32> | Allow certain specified users to do something.
`restricted_user_ids` | vector&lt;int32> | Restrict all specified users from doing something.

## Example

* 

  ```lua
  ```
  
  Response:
  
  ```js
  ```