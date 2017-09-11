Returns all active sessions of logged in user.

```lua  
getActiveSessions()
```

## Example

* Get all active sessions of logged in user.
  
  ```lua  
  getActiveSessions()
  ```
  
  Response:
  
  ```js
  
  {
    _ = "sessions",
    sessions = {
      {
        _ = "session",
        app_id = 2040,
        app_name = "Telegram Desktop",
        app_version = "1.1.19",
        country = "Jakarta Raya, Indonesia",
        device_model = "PC",
        id = "9138122827689891472",
        ip = "123.456.78.90",
        is_current = false,
        is_official_app = true,
        last_active_date = 1504139249,
        log_in_date = 1501752047,
        platform = "",
        region = "",
        system_version = "Linux"
      },
      {
        _ = "session",
        app_id = 2899,
        app_name = "TelegramCli",
        app_version = "1.6.3, TDLib 0.98",
        country = "Jakarta Raya, Indonesia",
        device_model = "Console",
        id = "-2499748363334306956",
        ip = "123.456.78.90",
        is_current = false,
        is_official_app = false,
        last_active_date = 1503939314,
        log_in_date = 1503938205,
        platform = "Unix Console",
        region = "",
        system_version = "UNIX/XX"
      },
      [0] = {
        _ = "session",
        app_id = 2899,
        app_name = "TelegramCli",
        app_version = "1.6.3, TDLib 0.98",
        country = "Jakarta Raya, Indonesia",
        device_model = "Console",
        id = 0,
        ip = "123.456.78.90",
        is_current = true,
        is_official_app = false,
        last_active_date = 1504152234,
        log_in_date = 1503937399,
        platform = "Unix Console",
        region = "",
        system_version = "UNIX/XX"
      }
    }
  }
  ```
