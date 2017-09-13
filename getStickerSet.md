Returns information about sticker set by its identifier. 

```lua
getStickerSet(set_id)
``` 

Field|Type|Description  
-----|----|-----------  
`set_id` | int64 | Identifier of the sticker set    

## Example

* Get information about sticker set `1326085115578679298`.
  
  ```lua
  getStickerSet(1326085115578679298)
  ```
  
  Response:
  
  ```js
  {
    _ = "stickerSet",
    emojis = {
      {
       -- emojis array --
      }
    },
    id = "1326085115578679298",
    is_archived = false,
    is_installed = false,
    is_masks = false,
    is_official = false,
    is_viewed = true,
    name = "GowthamGs",
    stickers = {
      {
        -- stickers array --
      },
      [0] = {
        _ = "sticker",
        emoji = "🗡",
        height = 512,
        is_mask = false,
        set_id = "1326085115578679298",
        sticker = {
          _ = "file",
          id = 406,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CAADBQADBgADYzNnEqJinsQLf3xQAg",
          remote_size = 15656,
          size = 15656
        },
        thumb = {
          _ = "photoSize",
          height = 128,
          photo = {
            _ = "file",
            id = 407,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABMmj8syAATvAeUKfoYu2o43AAIC",
            remote_size = 3200,
            size = 3200
          },
          type = "m",
          width = 128
        },
        width = 512
      }
    },
    title = "GowthamCR"
  }
  ```
  
