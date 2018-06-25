Returns a list of recently used stickers.

```lua
getRecentStickers(is_attached, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`is_attached` | Bool | Pass true to return stickers and masks that were recently attached to photos or video files; pass false to return recently sent stickers.  

## Example

* Get a list of recently used stickers.

  ```lua
  getRecentStickers(0)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickers",
    stickers = {
      [0] = {
        ["@type"] = "sticker",
        emoji = "😏",
        height = 512,
        is_mask = false,
        set_id = "435084598016212995",
        sticker = {
          ["@type"] = "file",
          expected_size = 16714,
          id = 13,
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
            id = "CAADBAADUQADI7sJBuL506EbG0qdAg",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 16714
          },
          size = 16714
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 4940,
            id = 12,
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
              id = "AAQEABOASGMwAARKOyD3klZV44sxAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 4940
            },
            size = 4940
          },
          type = "s",
          width = 128
        },
        width = 512
      }
    }
  }
  ```