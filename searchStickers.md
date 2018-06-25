Searches for stickers from public sticker sets that correspond to a given emoji.

```lua
searchStickers(emoji, limit, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`emoji` | string | String representation of emoji; must be non-empty.
`limit` | int32 | Maximum number of stickers to be returned.

## Example

* Searches for stickers from public sticker sets that correspond to emoji "😂".

  ```lua
  searchStickers("😂", 2)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickers",
    stickers = {
      {
        ["@type"] = "sticker",
        emoji = "😂",
        height = 512,
        is_mask = false,
        set_id = "858174108288942083",
        sticker = {
          ["@type"] = "file",
          expected_size = 79310,
          id = 31,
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
            id = "CAADAgADSQQAAs7Y6AsWc8YIQY37fQI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 79310
          },
          size = 79310
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 11026,
            id = 32,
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
              id = "AAQCABPJfLcNAAS2o7rpHO_QOKuIAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 11026
            },
            size = 11026
          },
          type = "m",
          width = 128
        },
        width = 512
      },
      {
        ["@type"] = "sticker",
        emoji = "😂",
        height = 442,
        is_mask = false,
        set_id = "365630041922469901",
        sticker = {
          ["@type"] = "file",
          expected_size = 57156,
          id = 33,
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
            id = "CAADAgADggUAApb6EgVxu1z2Nf6v6wI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 57156
          },
          size = 57156
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 110,
          photo = {
            ["@type"] = "file",
            expected_size = 6946,
            id = 34,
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
              id = "AAQCABOq9w8OAATxg2I-VSAIem9FAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 6946
            },
            size = 6946
          },
          type = "m",
          width = 128
        },
        width = 512
      }
    }
  }
  ```

