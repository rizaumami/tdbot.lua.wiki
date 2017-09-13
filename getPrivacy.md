Returns current privacy settings.

```lua
getPrivacy(key)
```

Field|Type|Description  
-----|----|-----------  
`key` | PrivacyKey | Privacy key.

# `PrivacyKey`

`PrivacyKey` | Description
-------------|------------
`UserStatus` | Privacy key for managing visibility of the user status
`ChatInvite` | Privacy key for managing ability of invitation of the user to chats
`Call` | Privacy key for managing ability to call the user

## Example
  
  * Get current privacy settings for managing visibility of the user status.
  
  ```lua
  getPrivacy('UserStatus')
  ```
  
  Response:
  
  ```js
  {
    _ = "privacyRules",
    rules = {
      {
        _ = "privacyRuleDisallowUsers",
        user_ids = {
          [0] = 345829823
        }
      },
      {
        _ = "privacyRuleAllowContacts"
      },
      [0] = {
        _ = "privacyRuleAllowUsers",
        user_ids = {
          [0] = 777000
        }
      }
    }
  }
  ```
  
  * Get current privacy settings for managing ability of invitation of the user to chats.
  
  ```lua
  getPrivacy('ChatInvite')
  ```
  
  Response:
  
  ```js
  {
    _ = "privacyRules",
    rules = {
      {
        _ = "privacyRuleAllowAll"
      },
      [0] = {
        _ = "privacyRuleDisallowUsers",
        user_ids = {
          345829823,
          [0] = 424607057
        }
      }
    }
  }
  ```
  
  * Get current privacy settings for managing ability to call the user.
  
  ```lua
  getPrivacy('Call')
  ```
  
  Response:
  
  ```js
  {
    _ = "privacyRules",
    rules = {
      [0] = {
        _ = "privacyRuleAllowAll"
      }
    }
  }
  ```
  
