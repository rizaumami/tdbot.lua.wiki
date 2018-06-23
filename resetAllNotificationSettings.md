Resets all notification settings to their default values.  
By default, the only muted chats are supergroups, the sound is set to "default" and message previews are shown.

```lua
resetAllNotificationSettings(callback, data)
```

## Example
  
* Resets all notification settings to their default values.  
  
  ```lua
  resetAllNotificationSettings()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
