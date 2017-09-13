Returns list of trending sticker sets.  

```lua
getTrendingStickerSets()
```

## Example

* Get list of trending sticker sets.  
  
  ```lua
  getTrendingStickerSets()
  ```
  
  Response:
  
  ```js
  {
    _ = "stickerSets",
    sets = {
      {
        -- trending sticker sets array --
      },
      [0] = {
        _ = "stickerSetInfo",
        covers = {
          [0] = {
            _ = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "328917524764688427",
            sticker = {
              _ = "file",
              id = 134,
              is_being_downloaded = false,
              is_being_uploaded = false,
              local_size = 0,
              path = "",
              persistent_id = "CAADAQAD8wYAAr-MkATF-Tge_US9oQI",
              remote_size = 47734,
              size = 47734
            },
            thumb = {
              _ = "photoSize",
              height = 128,
              photo = {
                _ = "file",
                id = 133,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AAQBABOBX_cvAAT2ati4RN3bIhCpAAIC",
                remote_size = 7200,
                size = 7200
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "328917524764688427",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "MariaDelCarmen",
        size = 46,
        title = "Maria del Carmen"
      }
    },
    total_count = 20
  }
  ```  
