Searches sticker set by its short name.  

```lua
searchStickerSet(name)
```

Field|Type|Description  
-----|----|-----------  
`name` | string | Name of the sticker set    

## Example
  
  * Searches "kabayankababayan "sticker set.
  
  ```lua
  searchStickerSet('kabayankababayan')
  ```
  
  Response:
  
  ```js
  {
    _ = "stickerSet",
    emojis = {
      {
        _ = "stickerEmojis",
        emojis = {
          [0] = "☺"
        }
      },
      {
        _ = "stickerEmojis",
        emojis = {
          [0] = "👌"
        }
      },
      {
        _ = "stickerEmojis",
        emojis = {
          [0] = "😑"
        }
      },
      [0] = {
        _ = "stickerEmojis",
        emojis = {
          [0] = "🤔"
        }
      }
    },
    id = "106963033770688513",
    is_archived = false,
    is_installed = true,
    is_masks = false,
    is_official = false,
    is_viewed = true,
    name = "kabayankababayan",
    stickers = {
      {
        _ = "sticker",
        emoji = "☺️",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          _ = "file",
          id = 4,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADfQMAAlACfAFtN6AMLk0ldQI",
          remote_size = 21696,
          size = 21696
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 3,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABOp6MsyAARJVZCf78pQyTc1AAIC",
            remote_size = 3492,
            size = 3492
          },
          type = "m",
          width = 71
        },
        width = 285
      },
      {
        _ = "sticker",
        emoji = "👌",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          _ = "file",
          id = 8,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADfwMAAlACfAGaLLFhuPCP4wI",
          remote_size = 27614,
          size = 27614
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 7,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABPtocoyAASEFJzwAAGtuKysAwACAg",
            remote_size = 4612,
            size = 4612
          },
          type = "m",
          width = 128
        },
        width = 512
      },
      {
        _ = "sticker",
        emoji = "😑",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          _ = "file",
          id = 6,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADgAMAAlACfAFhtXqG7gU9hQI",
          remote_size = 26196,
          size = 26196
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 5,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABOYkMoyAAS-gsg55MJperYLAAIC",
            remote_size = 4624,
            size = 4624
          },
          type = "m",
          width = 128
        },
        width = 512
      },
      [0] = {
        _ = "sticker",
        emoji = "🤔",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          _ = "file",
          id = 22,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADfAMAAlACfAEv6rD_7YKNPAI",
          remote_size = 31946,
          size = 31946
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 21,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABMH98syAASVtpnZW0dNyk0fAAIC",
            remote_size = 5360,
            size = 5360
          },
          type = "m",
          width = 128
        },
        width = 512
      }
    },
    title = "kabayankababayan"
  }
  ```
