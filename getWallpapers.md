Returns background wallpapers.

```lua
getWallpapers(callback, data)
```

## Example

* Returns background wallpapers.
  
  ```lua
  getWallpapers()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "wallpapers",
    wallpapers = {
      {
        ["@type"] = "wallpaper",
        color = 0,
        id = 114,
        sizes = {
          {
            ["@type"] = "photoSize",
            height = 248,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 83,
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
                id = "DAADBQATKUjKMgAECmy61kU1KXdhiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "m",
            width = 139
          },
          {
            ["@type"] = "photoSize",
            height = 480,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 82,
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
                id = "DAADBQATKUjKMgAEigtoqKSiJ_tgiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "n",
            width = 270
          },
          {
            ["@type"] = "photoSize",
            height = 960,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 81,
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
                id = "DAADBQATKUjKMgAE8BAWzIff4JpiiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "p",
            width = 540
          },
          {
            ["@type"] = "photoSize",
            height = 1002,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 80,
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
                id = "DAADBQATKUjKMgAErWic3XxNSzFdiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "q",
            width = 564
          },
          {
            ["@type"] = "photoSize",
            height = 1138,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 79,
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
                id = "DAADBQATKUjKMgAEK3vreL1LR2heiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "r",
            width = 640
          },
          {
            ["@type"] = "photoSize",
            height = 1280,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 78,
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
                id = "DAADBQATKUjKMgAEX6hu7gUtgRNfiAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "s",
            width = 720
          },
          {
            ["@type"] = "photoSize",
            height = 1920,
            photo = {
              ["@type"] = "file",
              expected_size = 0,
              id = 77,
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
                id = "DAADBQATKUjKMgAE2deUSa7yZKxciAMAAQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 0
              },
              size = 0
            },
            type = "t",
            width = 1080
          }
        }
      },
      { ... CUT. WALLPAPERS ARRAYS ... }
    }
  }
  ```