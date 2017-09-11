Returns user that can be contacted to get support.

```lua  
getSupportUser()
```

## Example

* Get user that can be contacted to get support.
  
  ```lua  
  getSupportUser()
  ```
  
  Response:
  
  ```js
  {
    _ = "user",
    first_name = "Telegram",
    foreign_link = {
      _ = "linkStateNone"
    },
    have_access = true,
    id = 460000,
    is_verified = true,
    language_code = "",
    last_name = "",
    my_link = {
      _ = "linkStateKnowsPhoneNumber"
    },
    phone_number = "42460",
    profile_photo = {
      _ = "profilePhoto",
      big = {
        _ = "file",
        id = 195,
        is_being_downloaded = false,
        is_being_uploaded = false,
        local_size = 0,
        path = "",
        persistent_id = "AQADAQADrKcxG-AEBwAJXjDbKQAEoVZdg3yvQhz3ZgACAg",
        remote_size = 0,
        size = 0
      },
      id = "1975685412399020",
      small = {
        _ = "file",
        id = 194,
        is_being_downloaded = false,
        is_being_uploaded = false,
        local_size = 0,
        path = "",
        persistent_id = "AQADAQADrKcxG-AEBwAJXjDbKQAEoX_NyX7Vc771ZgACAg",
        remote_size = 0,
        size = 0
      }
    },
    restriction_reason = "",
    status = {
      _ = "userStatusRecently"
    },
    type = {
      _ = "userTypeGeneral"
    },
    username = ""
  }
  ```
