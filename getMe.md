Returns the current user.

```lua
getMe()
```

## Example

* Returns the current user.

  ```lua
  getMe()
  ```

  Response:
  
  ```js
  {
    ["@type"] = "user",
    first_name = "Mentari",
    have_access = true,
    id = 24904272,
    incoming_link = {
      ["@type"] = "linkStateKnowsPhoneNumber"
    },
    is_verified = false,
    language_code = "",
    last_name = "",
    outgoing_link = {
      ["@type"] = "linkStateKnowsPhoneNumber"
    },
    phone_number = "621234567890",
    profile_photo = {
      ["@type"] = "profilePhoto",
      big = {
        ["@type"] = "file",
        expected_size = 0,
        id = 2,
        ["local"] = {
          ["@type"] = "localFile",
          can_be_deleted = false,
          can_be_downloaded = true,
          downloaded_prefix_size = 0,
          downloaded_size = 0,
          is_downloading_active = false,
          is_downloading_completed = false,
          path = ""
        },
        remote = {
          ["@type"] = "remoteFile",
          id = "AQADBQADzacxG1ACfAEACLIXHSwABDkQ5rMLq76zojAAAgI",
          is_uploading_active = false,
          is_uploading_completed = true,
          uploaded_size = 0
        },
        size = 0
      },
      id = "106963012346927565",
      small = {
        ["@type"] = "file",
        expected_size = 0,
        id = 1,
        ["local"] = {
          ["@type"] = "localFile",
          can_be_deleted = false,
          can_be_downloaded = true,
          downloaded_prefix_size = 0,
          downloaded_size = 0,
          is_downloading_active = false,
          is_downloading_completed = false,
          path = ""
        },
        remote = {
          ["@type"] = "remoteFile",
          id = "AQADBQADzacxG1ACfAEACLIXHSwABGJb2dSNxephoDAAAgI",
          is_uploading_active = false,
          is_uploading_completed = true,
          uploaded_size = 0
        },
        size = 0
      }
    },
    restriction_reason = "",
    status = {
      ["@type"] = "userStatusOnline",
      expires = 1527621976
    },
    type = {
      ["@type"] = "userTypeRegular"
    },
    username = "kuncen"
  }
  ```
