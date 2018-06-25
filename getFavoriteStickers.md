Returns favorite stickers.

```lua
getFavoriteStickers(callback, data)
```

## Example
  
* Get favorite stickers.
  
  ```lua
  getFavoriteStickers()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickers",
    stickers = {
      [0] = {
        ["@type"] = "sticker",
        emoji = "😜",
        height = 512,
        is_mask = false,
        set_id = "371489309322117125",
        sticker = {
          ["@type"] = "file",
          expected_size = 33924,
          id = 18,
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
            id = "CAADBQADPQIAAo_LJwVdMB_dQXl61wI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 33924
          },
          size = 33924
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 5786,
            id = 17,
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
              id = "AAQFABOPk8oyAARpJLBNJYUXKjJRAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 5786
            },
            size = 5786
          },
          type = "s",
          width = 128
        },
        width = 512
      }
    }
  }
  ```
