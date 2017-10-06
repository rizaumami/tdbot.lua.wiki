Returns favorite stickers.

```lua
getFavoriteStickers()
```

## Example
  
* Get favorite stickers.
  
  ```lua
  getFavoriteStickers()
  ```
  
  Response:
  
  ```js
  {
    _ = "stickers",
    stickers = {
      [0] = {
        _ = "sticker",
        emoji = "👌",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          _ = "file",
          id = 9,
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
            id = 8,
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
      }
    }
  }
  ```
